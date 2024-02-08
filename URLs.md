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

## Versions in Path

This file:

`https://github.com/OlegMoshkovich/Bldrs_Plaza/commits/main/IFC_STUDY.ifc`

Has multiple versions, that can be referenced directly by git sha hash path:
```
v1 https://github.com/OlegMoshkovich/Bldrs_Plaza/blob/5f424a0869345649d78f819d365ea642c4789458/IFC_STUDY.ifc
v2 https://github.com/OlegMoshkovich/Bldrs_Plaza/blob/4566a63cc29a0c7673db8ba992d597b16a671b87/IFC_STUDY.ifc
...
```

# App
App is **share**:

```
http://host/share/…
```

# Subject
## Implicit (default)

The default URL has no subject, as we will detect login credentials.  

## Explicit
If we grow to support multi-login like GDocs, we can do a backward-compatible insert of **subject** between app and view:

```
http://host/<app>/<subject>/<view>/...
```

To signal subject is present, use **/u** followed by a **login ordinal**:

```
http://host/share/u/0/<view>/...
```

Note, this could perhaps be a full email?  Like: /joe@example.com/

# View
View (or verb) for now just CadView with **/v**:

```
http://host/share/v/...
```

# Model
Model can either be a model in the current repository or a remote reference.

## Project
A reference to a file within the project is indicated with **/p** and then a local file path:

```
http://host/share/v/p/index.ifc
```

Here, haus.ifc is in the root serving folder of the application on GitHub pages, i.e. /docs/haus.ifc.

## Remote
For remote, for now just other GitHub files signaled with a **/gh** prefix:

```
http://host/share/v/gh/...
```

### GitHub Repository paths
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

## Element Reference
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

### Model Paths, UUID option
IFC ids are unique but may change over time if the exporting tool re-encodes the file.

So it may be more reliable to use UUIDs for the node, so instead of a path, the URL above might be:

```
https://host/share/v/p/index.ifc/00000-191239-AFEBC911-132E234A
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

# Feature Flags
See [URL Structure: State Tokens: Feature Flags](https://github.com/bldrs-ai/Share/wiki/Design:-URL-Structure:-Feature-Flags)

# State Tokens
See [URL Structure: State Tokens](https://github.com/bldrs-ai/Share/wiki/Design:-URL-Structure:-State-Tokens)