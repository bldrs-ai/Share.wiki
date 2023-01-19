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

## Camera Tokens
The camera token encodes the camera position and the target look at position:
```
https://bldrs.ai/share/v/p/index.ifc#c:-111.37,14.94,90.63,-43.48,15.73,-4.34
```

## CutPlane Tokens
The cut plane token encodes which cut planes are active and their offset:
```
https://bldrs.ai/share/v/p/index.ifc#p:x,z
https://bldrs.ai/share/v/p/index.ifc#p:x=1.234,z=2.345
```

## Feature State Tokens
Each feature that controls navigation stores its state with a unique prefix.  Current prefixes are:
```
“c”: camera
“i”: issues
“p”: cut-plane
```

## Application State Tokens
[Embedded applications](https://github.com/bldrs-ai/Share/wiki/Design:-Apps) should use a State Token to refer to their state.  State Tokens are required for *Cross-session persistence*.

Small amounts of state should be directly encoded as parameters, e.g. with camera, which includes the coordinates.  This state is implicitly persistent across sessions.

Larger amounts of state should be stored in browser datastructures or services, such as IndexedDB, or in Application backends.  The State Token can be used as the primary key for CRUD operations against backend stores, but that is the responsibility of the Application author.