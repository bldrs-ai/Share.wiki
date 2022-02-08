We use (Google Style Guide)[https://google.github.io/styleguide/] with the following customizations.

## Imports
- remove semi-colons from imports
- move {} imports after default imports
- group imports by section..
```
import NpmLib from 'NpmLib'
import { item } from 'OtherNpmLib'
import LowerPriority from '@mui' // self-hosted 
import Ours1 from './relative/path' // no .js or .jsx
import { ours2 } from './foo'
import svg, css, etc.
```

- double line between top-level defs, e.g. between import and first function
- move useStyles to end; default export should be first after import
convert const arrow to function
- move inline styles to useStyles section