When importing, your import order should adhere to the standards laid out below:

```js
// react libraries
import * as React from 'react';

// third-party libraries
import * as moment from 'moment';

// components
import Component from './Component';

// sagas (action creators)
import { loadComment } from '../../actions/CommentActions';

// helper functions
import { getClass } from '../../helpers/getClass';

// types
import { LOAD_NEW_NOTIFICATION_SUCCESS } from '../types';

// fixtures
import { fixtures } from './fixtures';

// styles
import './styles.scss';
```