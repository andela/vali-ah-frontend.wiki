The point of introducing this to the codebase is to prevent having to do this '../../../../' or '../../../../../' when importing files.

Instead of doing this:

```js
// components
import ContributionNav from '../../components/Contributions/ContributionNav/ContributionNav.component';
import ContributionForms from '../../components/Contributions/ContributionsForm/ContributionForms.component';
import LoadingGraphic from '../../components/LoadingGraphic/LoadingGraphic.component';
```

You do this:

```js
// components
import ContributionNav from 'components/Contributions/ContributionNav/ContributionNav.component';
import ContributionForms from 'components/Contributions/ContributionsForm/ContributionForms.component';
import LoadingGraphic from 'components/LoadingGraphic/LoadingGraphic.component';
```

What this does is to make all absolute import(ones without '../' etc) relative to the src/ directory except the ones for npm packages that are relative to the node_modules/ directory(like import React from 'react';).

This also works for `.scss` files,

Instead of doing this:
```scss
@import '../../common/theme';
```

You do this:
```scss
@import '~common/theme';
```

Notice the ~ at the beginning? that's important for scss files, as explained here

To read more on path resolution, check out the following links:

* https://webpack.js.org/concepts/module-resolution/
* https://stackoverflow.com/questions/10860244/how-to-make-the-require-in-node-js-to-be-always-relative-to-the-root-folder-of-t