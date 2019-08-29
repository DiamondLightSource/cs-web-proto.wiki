In the terminology of EPICS user interfaces, **macros** are simple string substitutions. At runtime a dictionary from macro name to value is available; any PV that contains a macro key should be replaced by one using the value:

If the dictionary is:

```
macros = {
    MACRO1: SUFFIX
}
```

and a PV has the name `PREFIX:${MACRO1}` it should *resolve* to `PREFIX:SUFFIX`.

We need to have dynamically-updating macros so that a PV in a display may change its resolved PV at runtime if the macro dictionary changes.

An additional requirement: if a component registers its interest in an unresolved PV name (such as `PREFIX:${MACRO1}`, at runtime it should have access to the resolved PV name(`PREFIX:SUFFIX`) as well as the updates associated with that PV.
