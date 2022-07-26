Share is a [Single Page Application](https://en.wikipedia.org/wiki/Single-page_application) written in [HTML](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics), [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS), [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)(es6+) and [JSX](https://reactjs.org/docs/introducing-jsx.html).

# Frameworks
Share uses the [React](https://reactjs.org/) component framework and [MUI Component Library](https://mui.com/).

As the user interacts with the application, major state changes are reflected as URL-based events with [React Router](https://reactrouter.com/).

The 3D viewer for IFC is [IFC.js](https://ifcjs.github.io/info/).

Authentication is handled via integrated with [Auth0](http://auth0.com).

We store settings in [HTTP cookies](https://en.wikipedia.org/wiki/HTTP_cookie), and use [Google Analytics](https://analytics.google.com/analytics/web/) to anonymously measure usage and effectiveness of the tool and track country of origin and demographic cohort to better understand user and market interest.

# Development
We test with [Jest](https://jestjs.io/), lint with [eslint](https://eslint.org/), build with [esbuild](https://esbuild.github.io/).

# Hosting
The code and issue tracking are at https://github.com/bldrs-ai/Share.  The website is as a static page using [GitHub Pages](https://pages.github.com/) and reachable at http://bldrs.ai.

# Detailed Design
## URL Structure

See the full [URL-Structure](https://github.com/bldrs-ai/Share/wiki/URL-Structure) specification.

## Privacy
See [Share: Privacy Design](https://docs.google.com/document/d/1JnX7D9cIXdlBd1LfWi3PW9wBAPeNI4tIlI_FVkELCS4/edit#)

# Code Walks
## IFC Scene Load
We inspect the URL in src/BaseRoutes and src/ShareRoutes.  If it matches an *.ifc from the project or somewhere on github, we load src/Containers/CadView with its path

CadView then has a bunch of react hooks to setup UI components and loads the scene with IFCjs:

https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L113

https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L146

The call to IFC.js is here:
https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L159

and setting up some click listeners here:
https://github.com/bldrs-ai/Share/blob/2d23baf/src/Containers/CadView.jsx#L228