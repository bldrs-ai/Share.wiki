# Design: Model Hosting

How Bldrs Share fetches GitHub-hosted models, why the architecture is what it is, and the constraints driving recent changes.

This page replaces the proxy-era design previously documented in [issue #1237](https://github.com/bldrs-ai/Share/issues/1237).

## Motivation: why the original proxy existed

The SPA needs to load model files (IFC, OBJ, FBX, GLB, STL, …) hosted on GitHub. There are two GitHub endpoints that hold raw bytes:

- **`raw.githubusercontent.com`** — for regular files committed in a repo.
- **`media.githubusercontent.com`** — for the actual blob behind a [Git LFS](https://git-lfs.com/) pointer, since `raw.githubusercontent.com` returns the pointer text rather than the underlying object for LFS-stored files.

The SPA has no way to know in advance whether a given file is LFS-stored — that's a property of the repo, not the URL. The original design solved this by fetching the first 64 bytes of the `raw.githubusercontent.com` URL via an HTTP `Range` request and inspecting the response: if the bytes start with `version https://git-lfs.github.com/spec/v1`, the file is LFS-stored and the SPA rewrites the URL to `media.githubusercontent.com/media/…`.

That probe required a `Range` header, which is not on the [CORS-safelisted request headers](https://developer.mozilla.org/en-US/docs/Glossary/CORS-safelisted_request_header) list, so the browser sends a CORS preflight `OPTIONS` request before the actual `GET`. **`raw.githubusercontent.com` does not honor that preflight** — it returns `403`. The probe could not be done from the browser.

The workaround was a small Go service, `bldrs-ai/gitredir`, deployed to Fly.io as `gitredir-prod` and reachable at `https://rawgit.bldrs.dev`. It sat between the SPA and GitHub, doing the `Range` probe server-side (no CORS), and either:

- Returning a `302` redirect to `raw.githubusercontent.com` (for non-LFS), or
- Returning a `302` redirect to `media.githubusercontent.com/media/…` (for LFS).

For users without an authenticated GitHub session, the SPA routed every model fetch through this proxy.

## Why the proxy was retired

The proxy was a single point of failure and on **2026-05-01** it failed in a hostile, hard-to-mitigate way. The Fly.io shared NAT egress IPv6 that `gitredir-prod` outbound traffic used (`2605:6440:d000:343::/64`) hit a noisy-neighbor block on `raw.githubusercontent.com` (Fastly RST-during-read on every connection). The proxy itself was up and healthy; its destination connections were being killed by Fastly's edge abuse protection because *some other* Fly tenant was misbehaving from the same shared egress range. Every unauthenticated demo load broke.

The immediate mitigation was to clone the Fly machine onto a different egress IP. That worked but is operationally noisy and would recur the next time a noisy neighbor poisons whatever IP we land on.

The structural problem with the proxy:

1. **It funnelled every public load through a single IP.** Compared to "every user fetches from their own browser, from their own residential / corporate IP", a single funnel is exactly the traffic pattern abuse-protection systems treat as suspicious. We were the small fish in a big NAT pool.
2. **Its only structural justification — the LFS Range probe — turned out to be unnecessary.** GitHub's [Contents API](https://docs.github.com/en/rest/repos/contents) has CORS enabled and **already returns an LFS-aware `download_url`**: for LFS-stored files it points at `media.githubusercontent.com/media/…` directly. For non-LFS files it points at `raw.githubusercontent.com/…`. Either way, the SPA can `fetch()` the URL the API hands back without doing any probing of its own.

Once that was confirmed (a quick `curl` spike with `Origin: https://bldrs.ai` against the relevant endpoints), the proxy had no remaining job. It was retired in PR [#1495](https://github.com/bldrs-ai/Share/pull/1495).

## Current architecture

### Public (unauthenticated) loads

The browser does everything:

```
SPA --GET-> api.github.com/repos/{owner}/{repo}/contents/{path}?ref={ref}
            (CORS allow-origin: *)
            ← 200 JSON: { sha, size, download_url, content?, encoding?, ... }

SPA --GET-> ${download_url}    (raw.github... or media.github...)
            (CORS allow-origin: *)
            ← 200 bytes
```

For files smaller than ~1 MB the Contents API returns the file body inline as base64 (`content` + `encoding: 'base64'`). The SPA can use that directly and skip the second `GET` entirely. For larger files the response carries only metadata + `download_url` and the SPA does the second fetch.

### Authenticated loads

Same shape, except the Contents API call goes through `https://git.bldrs.dev/p/gh` (the `share-oauth-proxy` Fly app) which injects the user's OAuth token. This was already the path for authenticated users before the rawgit retirement; it's unchanged.

### Rate limits

`api.github.com` allows 60 unauthenticated requests per IP per hour. Distributed across each user's own browser this is generous — one Contents API call per model load. Authenticated users get 5,000/hour per token. A user behind a corporate NAT that shares an IP with many other Bldrs users is the only realistic case where the limit could bite; if telemetry shows it ever does, the Loader can fall back to constructing the `raw.githubusercontent.com/{owner}/{repo}/{ref}/{path}` URL directly without the API hop (with the cost that LFS-stored public files would fail at that point).

## Code flow

The relevant entry points:

- **`src/loader/urls.js#dereferenceAndProxyDownloadContents`** — given a `github.com` URL, calls the Contents API (via Octokit configured with `GITHUB_BASE_URL_UNAUTHENTICATED=https://api.github.com`) and returns `[content_or_url, sha, isCacheHit, isBase64]`. `content_or_url` is the inline base64 body for small files (`isBase64: true`) or the `download_url` for larger ones.
- **`src/net/github/Files.js#getPathContents`** — wraps Octokit, normalizes the response.
- **`src/loader/Loader.js#load`** — orchestrates dereference, OPFS caching, and final fetch. For OPFS-on browsers the bytes go through the OPFS worker; for OPFS-off browsers `axiosDownload(derefPath)` does the final `GET`. For the `isBase64` case (inline content), `decodeBase64ModelData` decodes once and the loader skips the network entirely.
- **`src/OPFS/OPFS.worker.js#downloadModel`** — for OPFS-on, fetches the `download_url` directly and writes the bytes to OPFS, keyed by `{owner}/{repo}/{branch}/{path}` and the file's SHA.

`fetchAndHeadRequest` and the entire two-step JSON-wrapper protocol the worker used to talk to the proxy are gone. There is no longer a code path that depends on a server-side proxy for public loads.

## Caching

OPFS caching is unchanged from the proxy era and lives in `src/OPFS/`. Models are written keyed by repo + path + Git blob SHA. A successful Contents API response carries the SHA, so cache invalidation is automatic when the file changes upstream.

What is *not* yet done: edge caching of the Contents API response itself. The proxy did not cache effectively either, so this is a wash for now, but worth revisiting if API rate-limits become a concern.

## Test infrastructure

E2e tests must serve all traffic locally — see [`MEMORY.md`](https://github.com/bldrs-ai/Share/blob/main/PROXY_REMOVAL_PLAN.md) for the rule and rationale. The mocking strategy depends on the repo in the URL:

- **`bldrs-ai/test-models/*`** — the dev server serves fixtures end-to-end. Fixtures live under `src/tests/fixtures/github/bldrs-ai/test-models/main/` (mirroring the GitHub URL on disk), are copied into `docs/__test_fixtures__/` by `yarn test-flows-build`, and the MSW Contents API handler returns a `download_url` of `/__test_fixtures__/…`. The SPA fetches localhost; no per-test `page.route` and no service-worker / network-layer ordering games.
- **`cypresstester/*` and `Swiss-Property-AG/Momentum-Public/*`** — handled by per-test `page.route` + the existing inline-base64 stubs in `src/__mocks__/api-handlers-github.ts`. Kept on the legacy path so screenshot baselines stay valid; could be unified with the dev-server pattern as a follow-up.

A `blockExternalNetwork` helper in `src/tests/e2e/utils.ts` (auto-registered by `homepageSetup`) aborts requests to a denylist of real data hosts (`api.github.com`, `raw.githubusercontent.com`, `media.githubusercontent.com`, the retired rawgit proxy, auth0, openrouter.ai, `git.bldrs.dev`). If a test ever leaks past the mocks the abort is loud rather than silently succeeding against the real CDN.

## Decommissioning the proxy

`gitredir-prod` is currently `stop`-ed on Fly with the old machine retained as a backstop while Share runs on the new path in production. Final cleanup (destroy the Fly app, archive the [`bldrs-ai/gitredir`](https://github.com/bldrs-ai/gitredir) repo) lands after a 1–2 week soak. See `PROXY_REMOVAL_PLAN.md` in the repo root.
