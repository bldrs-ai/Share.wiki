We use [Google Style Guide](https://google.github.io/styleguide/) and eslint for automatic enforcement during checkin.  See the [Bldrs .eslintrc.js config](https://github.com/bldrs-ai/Share/blob/main/.eslintrc.js) for details.

# Additional Rules
We prefer to use eslint for all of our style rules, but this is a work in progress.  Here are rules that aren't captured by our eslint config.  

## File layout
- Default export should be first after import
- Classes and most important functions should be sorted to top of file.

### Imports
Import sort algorithm:
  1. Most remote to most local
     1. Node
     2. self-hosted node, i.e. '@'
     3. Other packages/directories
     4. This package directory
     5. css, then svg 
  2. defaults before named
  3. alphabetic

For example:
```
import NpmLib from 'NpmLib'
import {item} from 'OtherNpmLib'
import LowerPriority from '@mui' // self-hosted 
import OursOtherPackage from '../../up/here.jsx'
import OursThisPackage from './relative/path' // no .js or .jsx
import {ours2} from './foo'
import ShareCss from '../assets/Share.css' // CSS, then SVG, last
import ShareIcon from '../assets/2D_Icons/Share.svg'
```

### Functions
Top-level exported functions should use function keyword.  This was adopted early on to fix a problem (I don't remember what - Pablo), and is just the default for the project now.  We are open to revisiting this as a wholistic change.


### Styles
- Move useStyles to end of file
- Move inline styles to useStyles section