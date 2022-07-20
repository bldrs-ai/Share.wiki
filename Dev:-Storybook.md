Share is beginning (Jul 2022) to use [Storybook](https://storybook.js.org) for the cataloging, design, and development of its React components.

Using Storybook, you will be able to view components and interact with them (through modifying available properties).

Storybook runs as a separate process from the Share application and it does not interact with Share or any running development instances.

# Launching Storybook

To launch Storybook within the project (after cloning the repository), run the following command to start the Storybook server and open a new browser tab:

```
yarn install
yarn storybook
```

If a new browser tab containing Storybook does not automatically open for you, then instead navigate to http://localhost:6006.