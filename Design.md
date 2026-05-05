Bldrs Share is a high-performance, browser-based CAD/BIM viewer with GitHub integration for collaboration. Key features include drag-and-drop loading, navigation, editing, data export, and integration with GitHub for versioning and issue tracking.

The website is mostly a static page, served on Netlify, which has server-side support for react-router.  The production site is at http://bldrs.ai.

# General Structure

```
/src
  /Components    # React components, e.g. Nav, Notes, Search, Versions
  /Containers    # Major component groupings, e.g. CadView
  /OPFS          # local model storage
  /loader        # Loaders for different filetypes
  /net/github    # Backend support for Notes->Issues, repository access
  /store         # Zustand UI state
  /tools         # esbuild, jest, etc
```

- **Entry point**: `src/index.jsx` sets up the React application. It initializes Sentry for monitoring, wraps the app with providers (feature flags, routing, Auth0 authentication), and renders `BaseRoutes` which defines the main routing structure

- **Components & Containers**: Share uses the [React](https://reactjs.org/) component framework and [MUI Component Library](https://mui.com/).  Modular components are defined in `src/Components` and are organized into multi-component layouts in `src/Containers`, including the main CAD viewing page at `src/Containers/CadView.jsx`.

- **Routing & URL scheme**: As the user interacts with the application, major state changes are reflected as URL-based events with [React Router](https://reactrouter.com/).  `BaseRoutes.jsx` and `ShareRoutes.jsx` define the URL structure for loading models from local files (`/share/v/p/...`), uploaded models, or GitHub repositories (`/share/v/gh/:org/:repo/:branch/...`). Understanding this scheme is key to navigating and extending the app.  See [[Design: URLs]]

- **State management**: Global application state is handled with [Zustand](https://zustand-demo.pmnd.rs/). Each slice in `src/store` encapsulates domain-specific state (notes, search, versions, UI). When adding new features, create or extend slices accordingly.  `src/store/useStore.js` composes multiple slices such as apps, navigation, notes, and versions to create a single store instance used throughout the UI.  We also persist some UI settings in [HTTP cookies](https://en.wikipedia.org/wiki/HTTP_cookie)

- **Viewer & IFC**: The 3D viewer is forked from [IFC.js](https://ifcjs.github.io/info/).  The viewer uses `web-ifc-viewer` with custom extensions for highlighting and isolating elements, which live in (the poorly named) `src/Infrastructure`.  The [web-ifc](https://github.com/IFCjs/web-ifc) engine has been heavily modified for performance (faster, larger models) and complete IFC spec coverage.  See https://github.com/bldrs-ai/conway.  

- **Model loader**: `src/loader/Loader.js` handles different 3D formats (IFC, OBJ, STL, etc.), optionally downloading through GitHub proxies and caching results in OPFS. Review this when supporting new model types or tweaking performance

- **Offline caching (OPFS)**: The `src/OPFS` module uses the browser’s Origin Private File System (OPFS) to store models locally. Utility functions coordinate downloads, handle caching, and manage a worker process.  OPFS is a local filesystem maintained by the browser and inaccessible to other programs on the user's system


## Integrations

- **Auth0 Authentication**: Auth0 is used for user login and token management for other integrations like GitHub and Stripe.  Netlify functions handle Stripe webhooks for subscription events

- **GitHub**: The `src/net/github` directory integrates with GitHub via Octokit. `Http.js` provides helper functions to fetch resources with optional caching support using ETags.  GitHub API requests may be authenticated or unauthenticated depending on access token state

- **Google Analytics**: [Google Analytics](https://analytics.google.com/analytics/web/) is used to anonymously measure usage and effectiveness of the tool and track country of origin and demographic cohort to better understand user and market interest.  See [[Design: Privacy]]

- **Stripe**: `create-portal-session.js` under netlify/functions creates a Stripe billing portal session when users manage subscriptions


# Tools
- **Build**: [esbuild](https://esbuild.github.io/) (see `tools/esbuild/`). Environment variables are defined via `vars.dev.js`, `vars.prod.js`, and `vars.cypress.js`. The build output goes to the docs directory, used for static hosting or Netlify deployment
- **Lint**: [eslint](https://eslint.org/).  Google style, 2-space indent, no semi-colons
- **Unit tests**: [Jest](https://jestjs.io/); test files are siblings of their sources, with extensions of `.test.js(x)`.
- **Integration tests** with [Cypress](https://www.cypress.io/).

GitHub Actions workflows (`.github/workflows`) run all of these as checks on pull requests


# Error Handling
We have a mixed error handling system, but are moving towards more uniform boundaries:
  - WebWorkers should either handle an error to get a clean useful result object as intended, or bubble/throw errors up to the uniform `onerror` handler for the caller main thread to handle at the thread invocation area or in a reject handler of a promise.
  - React components should subclass from an AbstractComponent (TBD) that ensures a component mount/error/re-init lifecycle.


# Code Walks
## IFC Scene Load
The URL handling and IFC scene loading process supports permalinks, which is a little complicated since we intend to support a complex URL structure while preserving backward compatibility of the permalinks.

First, we inspect the URL in src/BaseRoutes and src/ShareRoutes.

[src/BaseRoutes](https://github.com/bldrs-ai/Share/blob/main/src/BaseRoutes.jsx#L43) checks if the path starts with '/share' and if so forwards to ShareRoutes.

[src/ShareRoutes](https://github.com/bldrs-ai/Share/blob/main/src/ShareRoutes.jsx#L38) matches 3 path patterns with a different pathPrefix (this looks redundant on a second read):
  - installed in project's serve directory (e.g. /share/v/p/index.ifc)
  - linked from GitHub (e.g. /share/v/gh/bldrs-ai/Share/main/index.ifc)
  - local load (/share/v/new/[file hash generated by browser].ifc)

[src/Share](https://github.com/bldrs-ai/Share/blob/main/src/Share.jsx) is called by ShareRoutes with a valid model path.

[src/Containers/CadView](https://github.com/bldrs-ai/Share/blob/main/src/Containers/CadView.jsx) is the main React container for the app.  It is called by Share, and then has a bunch of react hooks to setup UI components and loads the scene with IFCjs:

[CadView#onModelPath](https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L113)
[CadView#loadIfc](https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L146).  The call to [IFC.js](https://ifcjs.github.io/) is in this method [here](https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L159)

Further scene setup is handled after the IFCjs load, including setting click listeners [here](
https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L228)

## File download, OPFS, model hosting
See [[Design: Model Hosting]] for how the SPA fetches GitHub-hosted models, the history of the retired `rawgit.bldrs.dev` proxy, and the current direct-from-browser architecture.