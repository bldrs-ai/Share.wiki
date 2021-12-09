Bldrs 3d models are displayed using WebGL, which has widespread support in all major browsers, both on desktop and mobile.

Current testing targets:
* Browser: Chrome, Safari, Firefox, Brave
* OS: OSX, Android, iOS

_(please add an issue if you can provide a missing config!)_

It does have layout problems on all phones right now since we haven't yet done the work for multiple form factors.

In general:

1) Is there support for a given device's browser?
  - Check *from* the device's browser  (desktop, mobile, game console, etc.) https://get.webgl.org/
  - Status of implementations: https://get.webgl.org/get-a-webgl-implementation/
  - Detailed breakdown of feature support by browser:
    - https://caniuse.com/webgl
    - https://caniuse.com/webgl2

2) Does the layout look right?
  - Component layout will be a work in progress until MVP/Mid-Jan, to support:
    - Profile vs landscape
    - Multiple screen sizes (both # of pixels and also pixel density)
  - An early feature will also be a high quality issue/bug reporting system that includes device properties with screenshots and session state.
