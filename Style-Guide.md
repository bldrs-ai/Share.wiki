We use [Google Style Guide](https://google.github.io/styleguide/) with the following customizations.

# Syntax

## File layout
- Double line between top-level defs, e.g. between import and first function
- Default export should be first after import

### Imports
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

### Functions
Top-level exported functions should use function keyword.  This was adopted early on to fix a problem (I don't remember what - Pablo), and is just the default for the project now.  We are open to revisiting this as a wholistic change.

### Icons
Import icons with 'Icon' suffix:
```
import ShareIcon from '../assets/2D_Icons/Share.svg'
```

### Styles
- Move useStyles to end of file
- Move inline styles to useStyles section