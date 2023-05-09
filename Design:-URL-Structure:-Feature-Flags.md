Bldrs is using a `?feature=<feature name>` query param to enable experimental features and allow for progressive launch of complex features.

# Current Feature Flags
## Placemarks

This enables placemarks to be created in Notes and added to the scene, a la Google Maps.

Status: Work in progress.  See [#599](https://github.com/bldrs-ai/Share/issues/599).

Flag: `?feature=placemark`

e.g.:
```
https://bldrs.ai/share/v/gh/pablo-mayrgundter/freality/master/bldrs/example.ifc?feature=placemark
```

## Nav by Types

This modifies the NavTree to include a selector that switches the tree from hierarchy view to category view.

Status: Functionally complete.  Needs design review, [#720](https://github.com/bldrs-ai/Share/issues/720).

Flag: `?feature=navTypes`

```
https://bldrs.ai/share/v/gh/pablo-mayrgundter/freality/master/bldrs/example.ifc?feature=navtypes
```
