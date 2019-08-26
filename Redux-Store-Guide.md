We use the modular redux approach to bundle our actionTypes, actions and reducer in one module. This means that all the files related to one feature are structured to reside in one folder.

The store folder contains an index file, rootReducer file and the modules folder.

```js
store/
|- modules/
|- index.js
|- rootReducer.js
```

The index file is where the redux store is created.

The rootReducer imports all the reducers from the different modules and combine it into one reducer called the rootReducer.

The modules folder contain all the modules used in the app. Each module is put in separate folders in the modules folder and represents a particular feature.

### Modules

Each module:

* Contains the entire logic for handling only one concept in the project e.g auth, toaster, etc.
* Has an index file that exports a default function called reducer().
* The index file also exports all the actions creators needed in the module as functions.
* Has a types file where the action creator types are defined.
* Action types are usually in the form `npm-module-or-app/reducer/ACTION_TYPE`
* Action types are also defined using `UPPER_SNAKE_CASE`
* Contains the test relating to the module.

```js
store/modules/{module name}
|-- index.js
|-- types.js
|-- {module name}.test.js
```
### Types

```js
store/modules/{module name}/types.js
```

The types file contains the names of the actions that we are dispatching in the application. As earlier stated the names of the action types are defined in UPPER_SNAKE_CASE and its definition is always in the form `npm-module-or-app/reducer/ACTION_TYPE` e.g `vali-ah-frontend/dashboard/GET_CATEGORIES_SUCCESS`

Usage

```js
export const GET_XXXXXX_SUCCESS = 'vali-ah-frontend/{module name}/GET_XXXXXX_SUCCESS';
export type GET_XXXXXX_SUCCESS = typeof GET_XXXXXX_SUCCESS;

export const GET_XXXXXX_FAILURE = 'vali-ah-frontend/{module name}/GET_XXXXXX_FAILURE';
export type GET_XXXXXX_FAILURE = typeof GET_XXXXXX_FAILURE;
```

### Index

```js
store/modules/{module name}/index.js
```

This file contains all the action creators and reducers needed in that module

Usage

```js
// import actions
import * as types from './types';

// action creators
export const getXxxxxxSuccess = item => {
  return { item, type: types.GET_CATEGORIES_SUCCESS };
};

export const getXxxxxxFailure = () => {
  return { type: types.GET_Xxxxxx_Failure };
};

// reducer
export const reducer = (state = InitialState, action) => {
  switch (action.type) {
    case types.GET_XXXXXX_SUCCESS:
      return {
        ...state,
      };
    default:
      return state;
  }
};

export default reducer;
```

### Test

```js
store/modules/{module name}/{module name}.test.js
```

The test file is where all tests for the module is written.