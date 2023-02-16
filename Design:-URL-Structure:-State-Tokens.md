Part of [URL Structure](https://github.com/bldrs-ai/Share/wiki/Design:-URL-Structure).

# State Tokens
Share maintains navigation state in the URL.

## Param Syntax
```
::  param separator
:   label-value separator
,   list of values separator
=   named value assignment

e.g.
https://host/share/v/p/index.ifc#c:1,2,3::p:x=1.234,z=2.345
```

## Feature State Tokens
Each feature that controls navigation stores its state with a unique prefix.  Current prefixes are:
```
"c": camera
"i": issues
"m": placemark
"p": cut-plane
```

### Camera Token
The camera token encodes the camera position and the target look at position, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#c:-111.37,14.94,90.63,-43.48,15.73,-4.34
```

### Issue Token
The issue token encodes the currently active Note, which should be displayed next to the scene, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#i:1234
```
In the current implementation, this issue is also backed by a GitHub issue with the same ID.

### Placemark Token
The placemark token encodes the `x,y,z` location of a place in the scene, marked by an in-scene icon:
```
https://bldrs.ai/share/v/p/index.ifc#m:1.1,2.2,3.3
```
There maybe be many placemarks in the scene, but only 1 currently active. The currently active placemark will have a visually emphasized icon.  The default icon for the rest will be visually present, but deemphasized.

#### Possible extensions:
TODO(pablo)...
- Maybe multiple active tokens in a single URL?
- Maybe optional text label, e.g. `m:1,2,3,Hello%20World`

### Cut-Plane Token
The cut-plane token encodes the currently active cut planes, which reveal cross-sections of the model, e.g.:
```
https://bldrs.ai/share/v/p/index.ifc#p:y=-5.28,z=5.515
```
Each cut-plane may be active independent of the others, so a coordinate order is insufficient and the name of the plane must be present to disambiguate.

## Application State Tokens
[Embedded applications](https://github.com/bldrs-ai/Share/wiki/Design:-Apps) should use a State Token to refer to their state.  State Tokens are required for *Cross-session persistence*.

Small amounts of state should be directly encoded as parameters, e.g. with camera, which includes the coordinates.  This state is implicitly persistent across sessions.

Larger amounts of state should be stored in browser datastructures or services, such as IndexedDB, or in Application backends.  The State Token can be used as the primary key for CRUD operations against backend stores, but that is the responsibility of the Application author.