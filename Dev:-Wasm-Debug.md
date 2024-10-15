# WASM Debugging

It is possible, using the latest [Chrome Canary](https://www.google.com/chrome/canary/), to set breakpoints and view runtime scoped C++ variables from Conway-Geom while debugging via Share.

## Machine Configuration

1. Install [Chrome Canary](https://www.google.com/chrome/canary/)

2. Install [C++ Devtools Support](https://chromewebstore.google.com/detail/cc++-devtools-support-dwa/pdcpmagijalfljmkmjngeonclgbbannb?pli=1) (Restart Chrome Canary after installation)

3. Clone [conway](https://github.com/bldrs-ai/conway), [conway-web-ifc-adapter](https://github.com/bldrs-ai/conway-web-ifc-adapter), and [share](https://github.com/bldrs-ai/share)

4. Install dependencies for the above and build.

### Link Local Packages

We can link local packages to share, so when we make a change in conway (or specifically conway-geom) and build share, we can set breakpoints and view runtime variable values in our C++ source. 

`yarn link` basically advertises that the package listed in package.json is available locally, for any other package that wants to use it, and a corresponding `yarn link <that package>` will then use it instead of downloading.

5. From the conway root:

```
yarn link
yarn build
yarn build-profile-conway_geom-web
```

6. From the conway-web-ifc-adapter root:

```
yarn link @bldrs-ai/conway
yarn build
yarn link
```

7. From share root:

```
yarn link @bldrs-ai/conway-web-ifc-adapter
yarn build-conway-debug
yarn serve
```

Now that the packages are linked, navigate to share in Chrome Canary and open developer tools. From there, you can find the wasm C++ source files you want to debug, set break points, and view runtime variables. 

<img width="1724" alt="Screenshot 2024-10-15 at 3 11 17 PM" src="https://github.com/user-attachments/assets/c92848f2-b487-413c-b07b-0fddf07fe75b">


You can run `yarn unlink` in the conway and conway-web-ifc-adapter repos when you are finished to point back to the installed npm packages in share.

