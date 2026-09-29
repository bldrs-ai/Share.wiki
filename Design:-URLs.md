Share uses URLs for precise link sharing of model and application state.

We adopt a URL structure similar to Google Apps URL structure:
```
  http://<host>/<app>/<view>/<model>
```

Here are some examples for the current host='bldrs.ai', with app='share', view='v' and model='p/index.ifc' or its GitHub equivalent:

```
  http://bldrs.ai/share/v/p/index.ifc
```

When the user first visits:
```
  http://bldrs.ai
```

they are automatically navigated to the project logo:
```
  https://bldrs.ai/share/v/p/index.ifc#c:-111.37,14.94,90.63,-43.48,15.73,-4.34
```

If the path refers to an IFC file the IFC.js loader is used to load the file path and display it.

# Model
Models can be either local or remote.

[[Hosting: Local]]:

```
http://host/share/v/p/index.ifc
```
Here, index.ifc is in the root serving (build) folder of the application, i.e. /docs/index.ifc.

[[Hosting: GitHub]]:
```
http://host/share/v/gh/...
```

## GitHub Paths
GitHub repos are referenced by **organization** and **repository** name, followed by **branch and version** information and “public” for something.  To begin with we’ll just support public main branch.

```
http://host/share/v/gh/<org>/<repo>/<branch>/<filename>
```

E.g.:

```
http://host/share/v/gh/bldrs-ai/Share/main/public/index.ifc
```

The segment “bldrs-ai/Share/main/public/index.ifc” triggers an HTTP fetch to:

```
http://raw.githubusercontent.com/bldrs-ai/Share/main/public/index.ifc
```

## GitHub Versions

This file:

`https://github.com/OlegMoshkovich/Bldrs_Plaza/commits/main/IFC_STUDY.ifc`

Has multiple versions, that can be referenced directly by git sha hash path:
```
v1 https://github.com/OlegMoshkovich/Bldrs_Plaza/blob/5f424a0869345649d78f819d365ea642c4789458/IFC_STUDY.ifc
v2 https://github.com/OlegMoshkovich/Bldrs_Plaza/blob/4566a63cc29a0c7673db8ba992d597b16a671b87/IFC_STUDY.ifc
...
```

# Element Reference
Elements in IFC models are have unique IDs for each element in the building.  Adding an ID to the model gives an *Element Reference*.

```
https://host/share/v/p/index.ifc/84
```

## Element Path
Appending a sequence of Element IDs to the model path gives an *Element Path*.

```
https://host/share/v/p/index.ifc/84/103/138/160
```

Note, the path is purely navigational, showing containment structure of each element with its parent and children.  Meaning, the following two paths are equivalent *Element References*, but the first URL shows the a:

```
https://host/share/v/p/index.ifc/84/103/138/160
https://host/share/v/p/index.ifc/160
```

## STEP Occurrence Path
In a STEP assembly, one part may be placed many times, and every placement shares the part's IDs.  So the path for a STEP selection is the root's ID followed by the placement's *occurrence path*: the NAUO (assembly usage) IDs from the root down to it, plus the solid's own ID when one named body of a multi-body part is selected.  This selects exactly one placement, not every reuse of the part:

```
https://host/share/v/p/index.step/344/400/405/410/415
```

See [step-occurrence-selection](https://github.com/bldrs-ai/Share/blob/main/design/new/step-occurrence-selection.md).

## Multi-Selection
The path carries one element, so a selection of several (shift-click in the NavTree or the scene) keeps its first element in the path and lists all of them in the `sel` state token (below):

```
https://host/share/v/p/index.ifc/81/621#sel:e621,e396
```

# Search
Search params are anchored on a model or element path:

```
https://host/share/v/p/index.ifc?q=wall
https://host/share/v/p/index.ifc/84/103?q=wall
```

## GUID search
Raw GUIDs may be searched directly as query strings
```
# The front box in the Bldrs logo:
https://host/share/v/p/index.ifc?q=2IenVgx2bDVfGVjVGJn15E
```

# State Tokens
Share maintains navigation and view state in the URL hash, as a list of tokens.

## Syntax
```
;   token separator
:   label-value separator
,   list of values separator
=   named value assignment

e.g.
https://host/share/v/p/index.ifc#c:1,2,3,4,5,6;cp:y=1.234,z=2.345
```
A token with no value, e.g. `n:`, marks a panel or dialog as open.

## Feature State Tokens
Each feature stores its state with a unique prefix.  Current prefixes are:
```
"c":       camera
"cp":      cut planes
"d":       display: colors, wireframe, residency, and what's hidden or isolated
"sel":     multi-selection
"m":       placemark
"i":       notes (and the open note's ID)
"ic":      note comment
"n":       navigation tree open
"p":       properties panel open
"s":       search bar open
"v":       versions panel open
"open":    open-model dialog open
"share":   share dialog open
"apps":    apps drawer open
"about", "help", "login", "bot", "imagine": those dialogs open
```

### Camera Token
The camera token encodes the camera position and the target look at position, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#c:-111.37,14.94,90.63,-43.48,15.73,-4.34
```

### Cut-Plane Token
The cut-plane token encodes the currently active cut planes, which reveal cross-sections of the model, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#cp:y=-5.28,z=5.515
```
Each cut-plane may be active independent of the others, so a coordinate order is insufficient and the name of the plane must be present to disambiguate.

### Display Token
The display token carries what the Display menu sets and what's hidden or isolated.  Only what differs from the model's defaults is written, so a model in its default display has no token at all.
```
#d:color=src              the model in its source colors (default: auto-colored)
#d:wire=1                 wireframe
#d:res=40.memory          40% resident, memory-budget priority
#d:hide=e1234+e5678       two elements hidden
#d:show=nUpper%20Jaw/facc a part the loader hides by default, shown
#d:iso=o400.405.410.415   one STEP occurrence isolated
#d:color=src,hide=e12,iso=e34
```
`hide`, `show` and `iso` each take a `+`-separated list of *element refs*, a vocabulary shared across model formats:
```
e<id>             an element by ID: IFC elements, STEP products and assembly rows
o<id>.<id>…       a STEP occurrence, by its occurrence path (+ solid ID), as in the
                  STEP Occurrence Path above
n<name>/<name>…   a node of a scene-graph format (ADF, OBJ, GLB, …) by its
                  navigation-tree names below the model root.  Their IDs are
                  assigned in load order, so names are used.  Names are
                  percent-escaped; same-named siblings are numbered with `~2`,
                  `~3`…, and an unnamed node is `~1`.
```
Hidden state is written as a difference from the model's defaults, following the tree: hiding an element hides what's inside it, so hiding a tooth is written as just the tooth, and `show` brings back something hidden by default (such as ADF's landmark curves).  A link with no `hide`, `show` or `iso` leaves visibility as the model loads it.  Past about 1.5 kB the visibility terms are left out, and the Share dialog says so.

See [model-display-controls §6](https://github.com/bldrs-ai/Share/blob/main/design/new/model-display-controls.md).

### Selection Token
A multi-selection lists every selected element, in the same element refs:
```
https://bldrs.ai/share/v/p/index.ifc/81/621#sel:e621,e396
https://bldrs.ai/share/v/gh/bldrs-ai/test-models/main/adf/PM.adf#sel:nUpper%20Jaw/teeth/Tooth_07,nUpper%20Jaw/teeth/Tooth_08
```
It's written only for two or more elements; a single selection is the element path.  The path keeps the first element, so a link still opens with something selected where the token is dropped (past about 1.5 kB) or doesn't resolve.

### Notes Token
The notes token opens the Notes panel, and names the active note, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#i:1234
```
In the current implementation, this note is also backed by a GitHub issue with the same ID.

### Placemark Token
The placemark token encodes the `x,y,z` location of a place in the scene, marked by an in-scene icon:
```
https://bldrs.ai/share/v/p/index.ifc#m:1.1,2.2,3.3
```
There maybe be many placemarks in the scene, but only 1 currently active. The currently active placemark will have a visually emphasized icon.  The default icon for the rest will be visually present, but deemphasized.

## Application State Tokens
[Embedded applications](https://github.com/bldrs-ai/Share/wiki/Design:-Apps) should use a State Token to refer to their state.  State Tokens are required for *Cross-session persistence*.

Small amounts of state should be directly encoded as parameters, e.g. with camera, which includes the coordinates.  This state is implicitly persistent across sessions.

Larger amounts of state should be stored in browser datastructures or services, such as IndexedDB, or in Application backends.  The State Token can be used as the primary key for CRUD operations against backend stores, but that is the responsibility of the Application author.

Part of [[URLs]].

Bldrs is using a `?feature=<feature name>` query param to enable experimental features and allow for progressive launch of complex features.

# Feature Flags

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