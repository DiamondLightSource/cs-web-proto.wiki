In the terminology of EPICS user interfaces, **macros** are simple string substitutions. At runtime a map from macro name to value is available (the **macro map**); any PV that contains a macro key should be replaced by one using the value.

If the dictionary is:

```
macros = {
    MACRO1: SUFFIX
}
```

and a PV has the name `PREFIX:${MACRO1}` it should *resolve* to `PREFIX:SUFFIX`.

We need to have dynamically-updating macros so that a PV in a display may change its resolved PV at runtime if the macro map changes.

An additional requirement: if a component registers its interest in an unresolved PV name (such as `PREFIX:${MACRO1}`, at runtime it should have access to the resolved PV name(`PREFIX:SUFFIX`) as well as the updates associated with that PV. This is so that the user can see what PV is actually being displayed.

## Implementation

See also [[Redux]].

The following two points are challenging:

* The component is created with the unresolved PV name, but the middleware requires the resolved PV name in order to create the correct subscription.
* The component doesn't know the resolved PV name, but needs it at runtime; it therefore needs to be able to retrieve it from the store.

This may be achieved as follows:

* the macro map (as is natural global state of the application) is held in the store
* the map from unresolved PVs to resolved PVs is also held in the store
* when a subscription request for an unresolved PV is received, the middleware uses the macro map to resolve the PV name and create the subscription
* the component uses the unresolved name to get the resolved name from the store
  * it then retrieves the data for the resolved PV name from the store