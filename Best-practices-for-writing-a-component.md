## Components

* Each component should be in a separate file.

* Filename should be in PascalCase e.g class FooBar extends React.Component {}.

* Each component should have corresponding tests.

When writing a stateful component, you should order your component as follows:
```jsx
    class Foo extends React.Component {
         constructor(props) {
            super(props);
    
         };

         componentWillMount() {
            ...
         }

         componentDidMount() {
            ....
         }
         
         classMethod1() {
            ....
         }

         classMethod2() {
            ....
         }

         handler1 = () => {};
         handler2 = () => {};     

         render: void;
    }
```

First, your constructor should be the first thing you declare after your class. Please do note that this applies when you don't have class property otherwise they should come first.

* `constructor`
The second thing that should follow is React lifecycle methods, yes I know the constructor is part of the lifecycle methods too but since it's the method that start's the birth of your component I think it should stay there.

* `componentWillMount`
* `componentDidMount`
* `componentWillUpdate`

* any class methods you might want to include in your class that don't act as handlers for the component, e.g

```js
isValidUser() {
   ....
}
```

* your handlers i.e `clickHandlers` or `eventHandlers`

```js
onClickSubmit() 
onChangeDescription()
```

* the render method

```jsx
render() {}
```
When conditionally rendering element(s) or component(s) inline, JavaScript logical `&&` operator should be used.
For example,
Don't do this(notice the ''):
```jsx
    render() {
       const { showModal } = this.state.showModal;
       return (
          <div>
            {
               showModal
               ? (<Modal />) 
               : ''
            }
          </div>
       );
    }
```
Also, don't do this(notice the null):
```jsx
    render() {
       const { showModal } = this.state.showModal;
       return (
          <div>
            {
               showModal
               ? (<Modal />) 
               : null
            }
          </div>
       );
    }
```
Do this:
```jsx
    render() {
       const { showModal } = this.state.showModal;
       return (
          <div>
            {
              showModal 
              && (<Modal />)
            }
          </div>
       );
    }
```


## Naming Things

* action types - use constants, [NOUN]_[VERB], eg. SEARCH_TAGS_SUCCESS or LOAD_CONTRIBUTIONS_SUCCESS
* action creators - [verb]_noun eg. loadTagsSuccess(), loadContributionsSuccess()

## Concise Code
You don't need to keep typing `function` because javascript lexically captures the meaning of this with arrow functions and you can also write concise code
```js
  export const loadContributionsSuccess = (contributions) => {
       return {
         contributions,
         type: types.LOAD_CONTRIBUTIONS_SUCCESS
       };
  };
```
You can make this action creator even more concise. If the only statement an arrow function contains is the return statement you can wrap the curly brace that indicates the starting block and the end with parenthesis so that parser or the engine understands this as an expression rather than a block this makes your code more compact.i.e
```js
  export const loadContributionsSuccess = (contributions): interfaces.IContributionsActionProps => ({
      contributions,  
      type: types.LOAD_CONTRIBUTIONS_SUCCESS
  });
```