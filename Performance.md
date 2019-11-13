This page is for discussing performance considerations.

[This paper](files/epics-ui-performance.pdf) was an attempt to measure
performance of different EPICS UIs.
That paper used a Soft IOC with 500 PVs iterating from 0-99 at 10 Hz. The IOC was run locally on the machine to remove the effects of network variations.
Other resources from the paper can be found here: http://accelconf.web.cern.ch/AccelConf/ICALEPCS2013/html/sessi0n.htm (**TUMIB10**).

It would be interesting to replicate this setup with EDM, CS-Studio and CS-Web-Proto, first using local PVs and then PVAccess. At a later date, CA could be used but this has not yet been implemented for CS-Web-Proto.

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