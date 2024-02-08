Part of [[URLs]].

Bldrs is using a `?feature=<feature name>` query param to enable experimental features and allow for progressive launch of complex features.

# Current Feature Flags
## Apps
This enables [Apps](https://github.com/bldrs-ai/Share/wiki/Design%3A-Apps), a Side Drawer for an embedded iframe containing an app that interacts with the Share app.

Status: Work in progress.  See [these PRs](https://github.com/bldrs-ai/Share/pulls?q=is%3Apr+is%3Aclosed+matrix).

Flag: `?feature=apps`

e.g.:
```
https://bldrs.ai/share/v/gh/pablo-mayrgundter/freality/master/bldrs/example.ifc?feature=apps
```

Then click the App Store button to open the drawer:

<img width="228" alt="image" src="https://github.com/bldrs-ai/Share/assets/2480879/fba0483d-95db-4cfd-ada9-8c330a246958">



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

Flag: `?feature=navtypes`

```
https://bldrs.ai/share/v/gh/pablo-mayrgundter/freality/master/bldrs/example.ifc?feature=navtypes
```
