This page is for discussing performance considerations. See also:

* [[Performance with the Backend]]
* [[Performance Check with Profiler]]

# Summary

The target update rate is 10 Hz, an allocation of 100ms per update.

* If we render about 100 simple readbacks, it takes about 100 ms for the render to complete.
* If we send a waveform of about 100,000 points over a GraphQL subscription, we can maintain a rate of 10 Hz. It becomes more difficult at 1,000,000 points.
  * Note: the maximum number of pixels that you might render on a screen is about a million. If we are plotting a million points at 10 Hz then we are almost certainly being inefficient.
  * Note: a million points at 10 Hz might be 80 MB/s, not a realistic amount of data to manage anyway
* Pages are currently loading at a comparable rate to CS-Studio, but without the start-up overhead from CS-Studio.

# What is fast enough?

If cs-web-proto is as fast as pre-existing java-based tools then it can replace these tools. It is generally accepted that control system screens are not required to update faster than 10 Hz.

### Text updates

* I think 500 scalar PVs at 10 Hz using 10% of a CPU is clearly good enough.

### Plots

* The Diagnostics summary screen has a 2D plot of a PV with 786432 elements updating at 5 Hz
* For PVs with more than 1e6 elements we expect to encode in a video stream

### Data throughput

How fast do we need to get data into the browser over GraphQL? I suggest 5000x float PVs at 10Hz and 50x 100000 element float waveforms at 10Hz.

See also [[Performance with the Backend]], which suggests that we can transfer arrays of 1e5 elements at 10 Hz, but that 1e6 elements is more of a challenge.

### Page loading

I suggest an initial page load time of less than 5 seconds, and subsequent page loads of less than 2 seconds are good aims.

### Other 

Animations and screen updating should never make the mouse pointer lag, and click responses should feel instant. Not sure how to measure these...

### Comparisons

[This paper](files/epics-ui-performance.pdf) was an attempt to measure
performance of different EPICS UIs.
That paper used a Soft IOC with 500 PVs iterating from 0-99 at 10 Hz. The IOC was run locally on the machine to remove the effects of network variations.
Other resources from the paper can be found here: http://accelconf.web.cern.ch/AccelConf/ICALEPCS2013/html/sessi0n.htm (**TUMIB10**).

It would be interesting to replicate this setup with EDM, CS-Studio and CS-Web-Proto, first using local PVs and then channel access and PVAccess.

# Performance-related resources

See the following pages for performance related investigations with plenty of flame graphs and mishaps which I have been learning from:

- [React Performance Primer](https://hackernoon.com/react-performance-primer-64fe623c4821)
- [Breakdown of the available tools](https://www.debugbear.com/blog/measuring-react-app-performance)
- [Optimizing React in practice](https://marmelab.com/blog/2017/02/06/react-is-slow-react-is-fast.html)
- [Things which are always hard in React](https://medium.com/wix-engineering/two-mistakes-in-react-js-we-keep-doing-over-and-over-again-b1aea20fb3f0)
- the `about:performance` tab in Firefox gives limited information about the performance of different tabs

### Why Did You Render

This is a useful tool for determining why a component has rendered. [The documentation](https://github.com/welldone-software/why-did-you-render) is quite straight-forward.

To set it up in `App.tsx` using ES6 modules:

```
import whyDidYouRender from "@welldone-software/why-did-you-render";
whyDidYouRender(React);
```

I had to set a particular setting for the results to show up in the console:

```
PVWidget.whyDidYouRender = {
  logOnDifferentValues: true
};
```

# Results of Performance Testing

Our initial implementation of CS-Web-Proto had some significant problems which were causing problems as the number of PV-aware increased. Clearly this is not great for a control system. In this section I will detail the issues, using screenshots from the [Chrome profiler](https://calibreapp.com/blog/react-performance-profiling-optimization) in the hope that we will be able to identify these potential problems sooner in the future and avoid them.

We have made significant improvements from where we started!

## Rendering Every Widget on Update

The philosophy behind React components is to only update the parts of the DOM which have changed. This makes sense because why would you waste time and computing power re-drawing things which haven't changed? Best to leave them alone. React accomplishes this using their "diffing" algorithm, which performs a basic check on the props coming into an object to see if they are the same as they were before. For primitives such as strings and numbers, this works quite well!
```js
("this string" === "this string") === true
```
However, in JS, objects, arrays and functions can hold the same information but when compared, they are not identical.
```js
({a: 1} === {a: 1}) === false
``` 
The *reference* of the value is different - basically this information exists in a different place in memory and is therefore not the **same** object/array/function.
This causes a bit of a problem for React, as it means that if you are dynamically creating objects, or arrays, you can pass the same information, but trigger a render.

We have several hooks in the code which provide *Widgets* and *PVWidgets* with information.
And these hooks were dynamically creating  objects and triggering unnecessary renders.

The connection hook, `useConnection`, looks at our Redux store. When an update is made to the Redux store, it returns a brand new object with the new values of the store! So each hook saw this, assumed it needed to do something with this new object, and passed a new slice of the store with it's connected value down to the *PVWidget* it was connected to, triggering a render.

In the below image, 3 PV values update, one at a time, but each update causes all 3 *PVWidgets* to render! This means our render time is **O(n^2)** where **n** is the number of widgets!

![O(n^2) renders!](Images/BrokenRenderMultiplePVs.png)

Our rules hook was also causing a similar issue.

The fix was to create a custom comparison function for the [selector](https://react-redux.js.org/next/api/hooks#useselector) which looks *inside* the object to see if we actually need to trigger a render or not.
After that, one PV update triggered one PV:

![One render per PV update](Images/FixedRenderMultiplePVs.png)

This reduced the time to render 40 PVs from 1105 ms to 269 ms, and put us on an **O(n)** time for renders, so the difference only widens as the number of PVs increases.

## Throttling

The above change made a massive improvement to our performance, but you can see that React is committing changes and redrawing the screen on every PV update. This is fine when there are only a few updates coming in each second, but as you increase the number of updates to the numbers mentioned in the performance testing at the top of the page, this overhead starts to become a bit of a problem.
Wouldn't it be better if we could group updates together and then perform updating all at once?

This is known as **throttling** as you are controlling the rate of updates.
Given that most PVs will not update faster than 10Hz, a sensible throttling time for us is 0.1s, or 100ms.

In this image, 10 PVs are updated and the renders are all performed at once, meaning the browser only has to draw the DOM once.

![Throttled PV updates collected together](Images/ThrottledWorking.png)

This change also gave us a good boost in performance and is in line with performance optimisations used by other display managers and indeed many tools on the web.

For small numbers of PVs, this overhead is not particularly significant, but as the numbers increases it dominates over the render time of an individual widget.
Throttling reduced the time taken to render 1000 PVs from 3687 ms to 508 ms.
Essentially this is still and **O(n)** operation, but **n** is now the time taken to render a single widget, rather than the time taken to diff the entire tree plus draw it on the screen.

## Separating the parts of a widget that update 

See [this pull request](https://github.com/dls-controls/cs-web-proto/pull/143).

Calculating widget props is quite expensive. An initial implementation recalculated all props each time a PV value changed; separating `ConnectingComponent` meant that only the props that needed access to the PV value were recalculated, improving performance significantly.


# Summary

Be careful when passing objects, arrays and functions as props!
They must be handled with care and crafting a specific selector can improve performance massively.

Also be careful with the Redux store and make sure you are using it properly.

Throttling is not that difficult but will help reduce the workload if you are expecting a lot of updates.