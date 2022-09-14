Share is being developed to host applications from third-party developers.

# API (DRAFT)
Applications should choose one of the deployment options above.  The API for interacting with Bldrs will be determined by the deployment option.

## Library
  - Inputs: instance of IFCjs IfcViewerAPI and the model object it returns for the currently loaded IFC file.
  - React Hooks:
    - useLocation: recommended accessed is via src/location.js to access the URL to pass (See Embedded Application Tokens below).
    - useIsMobile: src/Components/Hooks.jsx

## IFrame

### Embedded Application Tokens
Embedding via IFrame should register permalink state with [Embedded Application Tokens](https://github.com/bldrs-ai/Share/wiki/Design:-URL-Structure#embedded-application-tokens).

### window.PostMessage
We are open to use of the [SendMessage Web API](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) to send events between Share and Apps.  These are intended to send data associated with State Tokens, e.g. to receive a reference to the loaded model.

Please let us know what messages you would like to receive or send.

# Deployment options

## Library Component
In this option, the Author develops their app in their own repo, and packages it for distribution as an NPM.  The Author sends or points Bldrs team to the NPM.  Bldrs includes it in future builds.  We use NPM semantic versioning, with email or Discord communications to notify when a reload is required.
  - Repo: Author's repository, public or private
  - Code distribution: NPM, optionally obfuscated
  - API: Full Access to Share system.  See src/Components for examples.
  - Permissions: Within application context. Bldrs will do full code review of source in either public or private repository.
  - Ideal for: Smaller apps, e.g. calculators.

## Embedded iframe
In this option, the Author develops their app and Share embeds it inside an iframe.  

### With Modules hosted in Share
This method is identical to Library Components except for the process model.  IFrames are isolated from the container page must pass state via the iFrame API discussed above.

  - Ideal for: Complex apps.
