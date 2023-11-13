- Option 1: GH API, but this is 60 calls / hour / IP unauth'd [GH Rest API](https://docs.github.com/en/rest/overview/rate-limits-for-the-rest-api?apiVersion=2022-11-28).  So we take it from this that the intended SLO is ad hoc CLI requests.  Should not be relied on for regular production use.
  - So maybe for super-casual anonymous public users, this might be fine.
- Option 2: RGHUC can be accessed directly via browser fetch calls via HTTP (and might be the path given back by Octokit) and these are not explicitly rate limited (tho maybe there's CDN/DDoS stuff we haven't seen/in exceptional circumstances)
  - Therefore we use a resolution strategy where we probe the RGHUC endpoint and in the case of LFS will get back a git LFS forwarding header, which we take as a signal to switch to MGHUC.
  - This CANNOT be a `fetch` and MUST be an XHR because we need to send custom HTTP headers, mamely:
    - Range header is used to fetch first 64 bytes of the object, which AT THIS POINT we still don't know if it's an LFS pointer or an actual sizeable regular Model file.  That's why the Range request.
    - We think this makes us very good users wrt GitHub resources and expectations on public services.
    - That triggers XHR
    - That triggers CORS
    - CORS is explicitly denied on RGHUC, which we expect e.g.:
      - html5 web player, would have many small range requests (which we use as a header check) to download the movie as it gets played.

For anyone at GH Reading this, please add a marker to the HTTP response on GHUC that lets us easily detect LFS without needing to download and evaluate the content itself/range-request.

For example:

- RAW_GIT_PROXY_URL: https://rawgit.bldrs.dev/r is used in Prod & Deploy Previews, but 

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