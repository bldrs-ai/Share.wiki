# Development Process

Bldrs is developing Share mostly in the open.  We're following a lifecycle like this:

User feedback -> summarized requirements -> Requirements -> UX (epics, stories, tasks) -> UX-to-GitHub issue mapping -> code and deployment

## Build & Include IFC files to publish
Build the static serving directory, including any of your IFC files

```
> cp $IFC_FILES ./public # Optional if you have IFC files to publish
> yarn build # copies static assets from ./public
> yarn serve # to test IFC files
# IFC files now hosted at http://localhost:8080/
```

Your files will now serve from the path ```/share/v/p/...```. E.g. the _index.ifc_ in the build directory is linked as:

https://localhost:8080/share/v/p/index.ifc

or on localhost as:

https://&lt;your site&gt;/share/v/p/index.ifc

