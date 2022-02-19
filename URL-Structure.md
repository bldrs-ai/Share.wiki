We adopt a URL structure similar to Google Apps URL structure:

```
http://host/<app>/<view>/<model>
```

which when fully expanded becomes:

```
http://host/share/v/p/index.ifc
http://host/share/v/gh/buildrs/Share/main/public/index.ifc
```

## App
App is **share**:

```
http://host/share/…
```

## Subject
### Implicit (default)

The default URL has no subject, as we will detect login credentials.  

### Explicit
If we grow to support multi-login like GDocs, we can do a backward-compatible insert of **subject** between app and view:

```
http://host/<app>/<subject>/<view>/...
```

To signal subject is present, use **/u** followed by a **login ordinal**:

```
http://host/share/u/0/<view>/...
```

Note, this could perhaps be a full email?  Like: /joe@example.com/

## View
View (or verb) for now just CadView with **/v**:

```
http://host/share/v/...
```

## Model
Model can either be a model in the current repository or a remote reference.

### Project
A reference to a file within the project is indicated with **/p** and then a local file path:

```
http://host/share/v/p/index.ifc
```

Here, haus.ifc is in the root serving folder of the application on GitHub pages, i.e. /docs/haus.ifc.

### Remote
For remote, for now just other GitHub files signaled with a **/gh** prefix:

```
http://host/share/v/gh/...
```

#### GitHub Repository paths
GitHub repos are referenced by **organization** and **repository** name, followed by **branch and version** information and “public” for something.  To begin with we’ll just support public main branch.

```
http://host/share/v/gh/<org>/<repo>/<branch>/<filename>
```

E.g.:

```
http://host/share/v/gh/buildrs/Share/main/public/index.ifc
```

The segment “buildrs/Share/main/public/index.ifc” triggers an HTTP fetch to:

```
http://raw.githubusercontent.com/buildrs/Share/main/public/index.ifc
```

### Model Paths
IFC models have nested structure, with unique IDs for each element in a hierarchy.  For example:

```
https://host/share/v/p/index.ifc/84/103/138/160/93485
```

We will call the section '/84/103/138/160/93485' the *Element Path* for IFC files.

This identifies the slab of this building.

#### Model Paths, UUID option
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
