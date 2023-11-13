- RAW_GIT_PROXY_URL: https://rawgit.bldrs.dev/r is used in Prod & Deploy Previews, but 

RGHUC can be accessed directly from the browser via HTTP (and might be the path given back by Octokit) EXCEPT in the case of LFS, which needs an additional resolution step.  For example:

Normal (small) file on RGHUC:
```
# Script origin: bldrs.ai
# GH Web UI https://github.com/bldrs-ai/Share/blob/main/public/index.ifc
# GH Web "Raw" link is different:
GET https://github.com/bldrs-ai/Share/raw/main/public/index.ifc
302 https://raw.githubusercontent.com/bldrs-ai/Share/main/public/index.ifc
GET https://raw.githubusercontent.com/bldrs-ai/Share/main/public/index.ifc
200 OK
```

Large file on GH redirects to a different hosting service at media.githubusercontent.com:
```
# Script origin: bldrs.ai
# GH Web UI https://github.com/bldrs-ai/test-models/blob/main/ifc/sp/sp-469MB.ifc
# GH Web "Raw" link
GET https://github.com/bldrs-ai/test-models/raw/main/ifc/sp/sp-469MB.ifc
302 https://media.githubusercontent.com/media/bldrs-ai/test-models/main/ifc/sp/sp-469MB.ifc
200 OK
```

Trying to access the same Large File via RGHUC, the "content" is now a pointer to GIT LFS.

NB: this is actually how git works directy as well.
```
> GET https://raw.githubusercontent.com/bldrs-ai/test-models/main/ifc/sp/sp-469MB.ifc
> 200 OK
version https://git-lfs.github.com/spec/v1
oid sha256:95c759717fd19df68cf84bb7c0f66aeddeebed93b439837544ddb22898b29136
size 492003755
```

If we try usual RGHUC resolution from JS, we get CORS pre-flight OPTIONS check, bc of browser security model.
- Usually CORS OPTIONS comes back 200 OK
- But CORS to RGHUC is 403.
```
> curl -I -X OPTIONS https://raw.githubusercontent.com/bldrs-ai/test-models/main/ifc/sp/sp-469MB.ifc
HTTP/2 403
```