http://busypeoples.github.io/post/react-component-lifecycle/
https://facebook.github.io/react/docs/react-component.html

### PropTypes is used for ___ ?

-   getInitialState
-   Validation
-   getPropsValue
-   getDefaultProps
-   **typechecking**

### Which statement about ReacJs is correct?

* ReactJs uses MVC pattern to manipulate data flow inside application, that's why it's so easy to build native applications with it.
* **With ReactJs you can write HTML in JS with JSX**
* With ReactJs you extend HTML with custom ReactJs bindings
* ReactJs is a closed source library produced by Facebook and used by many big companies in production: Airbnb, Facebook, Twitter and others
* ReactJs is fast because it has no virtual DOM and directly manipulates HTML document with MVC pattern
* ReactJs uses flux pattern instead of virtual DOM to manipulate singleton CSS objects

### How to set ReactJS global configuration?

-   React.configure
-   React.register
-   **ReactJs does not provide global configuration**
-   React.setConfig

### Which of the following is true about Flux Dispatcher?

-   **The dispatcher is used to broadcast payloads to registered callbacks.**
-   Dispatcher is used to checking changes in DOM.
-   The dispatcher is used to set state in React application.
-   The dispatcher is used to send data to components.

### What kind of application architecture is widely used together with ReactJs?

-   **Flux**
-   Flux with MVC
-   MVC
-   Singleton
-   Flex
-   Rex pattern
-   Fluxation architecture
-   JSX architecture

### Can you use ReactJs without flux?

-   Yes, but then you will have to use MVC
-   **Yes**
-   No
-   No, it’s in core of ReactJS

### What is the correct value of the children proptype?

```js
  propTypes: {
    children: React.PropTypes.string.isRequired
  }
```
-   12
-   `['test', 'test2']`
-   99.66
-   **'test1'**

### Which of the following is the correct data flow in a flux application?

-   Action->Dispatcher->View->Store
-   **Action->Dispatcher->Store->View**
-   Dispatcher->Action->Store->View
-   Action->Store->Dispatcher->View
-   None of the above

### Why do you need dispatcher in flux?

-   **To register store’s callbacks**
-   To create action creators
-   It’s not needed in flux, you can just manipulate store directly
-   Dispatcher is required by Redux
-   To manipulate store directly without any additional actions

### What is wrong with the following code?

```js
  MyComponent.propTypes = {
    name: React.PropTypes.string
  }
  MyComponent.defaultProps = {
    name: ‘My name’
  }
```

-   defaultProps should be defaultProperties
-   MyComponent.propTypes is a function not an object
-   **nothing is wrong**
-   default value is not necessary

### Which is true for ReactJS components defined as pure JS functions?

-   **Pure function component have only render method defined**
-   Pure function component do not have lifecycle methods or propTypes
-   It’s possible to set defaultProps for pure function component
-   Pure function component has everything what ES6 class has, but you can’t use inner state of the component, only way to mutate data is to fire new action and wait for props update

### What will happen if parent component will fire render function?

-   Child components will fire render functions too to keep all UI state up to date
-   **Child components will fire shouldComponentUpdate**
-   Child components will fire shouldComponentUpdate only if store was updated during running render function of parent component
-   Child components will fire shouldComponentUpdate only if state was updated during render of parent

### What is needed to write ReactJs application with ES6 classes and have cross-browser support?

-   Webpack or browserify to generate ES4 code
-   Babel to transpile code to ES5
-   Babel with es2015 plugin to transpile code to ES5
-   Babel with CLI support
-   **Babel with react and es2015 presets**

# What is the first place to start optimizing speed of ReactJs application?

-   You don’t need to optimize, Facebook already done it with virtual DOM
-   Make better architecture of stores
-   **Use more inner state of components, stop firing too many actions**
-   Use component events to reduce render function calls
-   Don’t use setState function
-   Use props combined with inner component state

### What does ReactJs provide?

-   Encapsulation for reusable components
-   **Sync between DOM and data**
-   Full framework with all tools to build modern web application
-   Fast forms validation
-   Objective-J for web
-   It allows to write JS application with latest technologies like ES6 or even ES7

### How transform JSX code in browser?

-   With Babel stand alone build
-   **Standard Babel and react preset**
-   JSXTransformer is recommended by Facebook starting from ReactJs v0.15
-   You can’t use JSX in browser, must transpile it to ES5 before sending to browser

### Do you need to add key property on ReactJs elements?

-   **Keys must be provided for list elements so ReactJs will know which element changed when state or props changes**
-   Keys must be provided for list elements to work faster
-   Keys should be provided for list elements
-   Yes, keys must be provided for all elements

### How set custom html inside ReactJs component?

-   **V**`<div dangerouslySetInnerHTML={{__html: 'Some custom html'}} />`
-   `<div dangerouslySetInnerHTML={'Some custom html'} />`
-   `<div innerHTML={'Some custom html'} />`
-   `<div innerHTML={{__html: 'Some custom html'}} />`
-   `<div innerHTML={{html: 'Some custom html'}} />`
-   `<customHtml>Some custom html</customHtml>`
-   `<dangerouslySetInnerHTML>Some custom html</dangerouslySetInnerHTML>`

### Which of the following is true about React Library? (choose all that apply)

-   Make AJAX requests
-   **Update DOM-tree**
-   **React on events**
-   Store data

### What will happen to the state if you click the `<div>`

```js
  constructor() {
    super();
    this.state = {
      status: ‘no status’
    };
  }
  handleClick() {
    this.setState({status: ‘I am fine!’});
  }
  render() {
    return (
      <div onClick={this.handleClick}> click me </div>
    );
  }
```

-   return false
-   fatal error
-   syntax error
-   **updates the status state to ‘I am fine’**

### Which statement about propTypes is incorrect?

-   It improves auto completion for some IDEs
-   **It provides easier checking of production code**
-   It’s easy to define required props for each component
-   If used with isRequired property, it automatically checks if property value is available while developing
-   If used with isRequired property, it automatically checks if value is undefined while developing

### Will and if yes, when and how immutable data will make big ReactJs application faster?

-   Immutable data is one more abstraction layer and it will make application slower, but it will introduce better overall developer experience
-   For complicated data structure immutable data provides faster comparison
-   Immutable data won't provide better performance because it requires more CPU cycles and RAM to create new objects on every change
-   **Immutable data use smart history cache when multiple mutations are done for same object, which provides easier shouldComponentUpdate implementation**
-   Immutable data will perform faster because it doesn't create new pointers for every object, like normal objects do
-   Immutable data will perform better because of abstracting prototype chain for all Object type data structures

### Which statement about ReactJs is incorrect?

-   **ReactJs alone can be used to write native applications for Android and iOS**
-   ReactJs can keep state out of the DOM while passing data through application
-   ReactJs app can be rendered on the server
-   ReactJs is used by Facebook.com in production
-   You must know JavaScript to write ReactJs app
-   ReactJs encourages writing html inside js file

### Which function is invoked just before render() during component update?

-   componentDidMount()
-   componentInit()
-   **componentWillUpdate()**
-   beforeRender()

### ReactJS is developed by ___ ?

-   Google
-   **Facebook**
-   Apple
-   Adobe

### Which function is invoked just before render() during initial rendering?

-   componentDidMount()
-   componentBeforeOccur()
-   componentWillReceiveMount()
-   **componentWillMount()**

### Which of the following are correct React PropTypes? Check all that apply.

-   **symbol**
-   **node**
-   boolean ?? bool
-   **array**
-   function ?? func

### What is default css display value for ReactJs web application?

-   inline
-   flex
-   block
-   **browser dependent**??
-   none
-   inherit
-   inline-block

### Which of the following is the correct way to create links for the react component?

-   **V** `<a href={'https://www.facebook.com/'}>Link1</a>`
-   `<a link-to={testContainer}>Link1</a>`
-   `<a href={[to-component]}>Link1</a>`
-   `<a href-to={‘https://www.facebook.com/’}>Link1</a>`

### Which of the following is/are not a valid component event?

-   ondblclick
-   onmousemove
-   onclick
-   onblink
-   **None of these.** (All of these)

### What is incorrect with the following component?

```js
  class MyComponent extends React.Component {
    render() {
      return (
        This is a component
      );
    }
  }
```

-   **react render**
-   react component
-   class should be replaced by className
-   render should not be a function

### How to set css class on div in ReactJs component?

-   **< div className="name" />**
-   `<div class="name" />`
-   `<div class={'name'} />`
-   **< div className={'name'} />**
-   `<div cssClass={'name'} />`
-   `<div ngClass={'name'} />`
-   `<div rClass={'name'} />`

### To disable animations, you can add ___ ?
Note: There may be more than one right answer.

-   **transitionEnter={false}**
-   **transitionLeave={false}**
-   transitionLeave=false
-   All of the above

### Can you use ReactJs with AngularJs on same web application?

-   No, because both are using virtual DOM
-   **Yes**
-   No, because you can have only one view layer related library per project while using webpack, babel or browserify
-   No, because ReactJs will re-render all html after initial load

### Which event is best used to update state after props were changed?

-   shouldComponentUpdate
-   componentReceivedProps
-   **componentWillReceiveProps**
-   componentUpdated
-   componentWillUpdate
-   shouldComponentUpdateState
-   componentDidUpdate
-   forceUpdate

### How many nodes should render() method return?

-   3
-   2
-   **1**
-   0

### Can you use ReactJs with NodeJS?

-   No, because ReactJS is view layer in MVC and you can’t run views on server
-   No, you can’t run ReactJs application on server side, it’s client side library.
-   **Yes, you can render ReactJs application on NodeJS server and deliver to browser, but only as static html**
-   Yes, you can render ReactJs application on NodeJs server and deliver it to browser

### Which of the following are basic principles of Redux? (choose all that apply)
Note: There may be more than one right answer.

-   Changes are made with class
-   **Changes are made with pure function**
-   **State is read-only**
-   Multiple data source path

### In React.Component, the following method ____ fires immediately after the initial render?

-   componentWillMount() { }
-   **componentDidMount() { }**
-   componentDidUpdate() { }
-   componentWillUnmount() { }

### In React.Component which Method fires before rendering with new props or state?

-   shouldComponentUpdate() { }
-   **componentWillUpdate() { }** [link](http://busypeoples.github.io/post/react-component-lifecycle/)
-   componentDidUpdate() { }
-   componentWillUnmount() { }

### Which describes FLUX architecture?

-   **single directional data flow**
-   **dispatcher**
-   **action creator**
-   **store**
-   view layer

[Flux Overview](https://facebook.github.io/flux/docs/in-depth-overview.html#content)

### What are the Animation Events? (choose all that follow)
Note: There may be more than one right answer.

-   onAnimationStop
-   **onAnimationStart**
-   **onAnimationEnd**
-   **onAnimationIteration**

### What are the Component properties? (choose all that apply)
Note: There may be more than one right answer.

-   this.isMounted
-   **this.props**
-   **this.state**
-   this.ref
-   this.render

### What does acronym JSX mean?

-   Jquery Syntax Extension
-   JavaScript Syntax Extension
-   Javascript Syntax Evaluation
-   Javascript Specific Extension
-   **JavaScript XML**

### Which code snippet allows you to set a value on a button click event?

-   -
    ```js
      class App extends React.Component{
        constructor(){
          super();
          this.state ={data: 'testing'};
        }
        buttonClick(){
          this.setState({data: 'Mjhos'});
          this.setState = {data: [] }
        }
        render(){
          return <div>
          <button onClick={this. buttonClick.bind(this)}>Click Me!</button>
          </div>
        }
      }
      React.render(<App/>,document.getElementById('app'))
    ```
-   -
    ```js
      class App extends React.Component{
      constructor(){
        super();
        this.state ={data: 'testing'};
      }
      buttonClick(){
        this.setState{data: 'Mjhos'};
      }
      render(){
        return <div>
          <button onClick={this. buttonClick.bind(this)}>Click Me!</button>
        </div>
        }
      }
      React.render(<App/>,document.getElementById('app'))
    ```
-   -
    ```js
      class App extends React.Component{
        constructor(){
          super();
          this.state ={data: 'testing'};
        }
        buttonClick(){
          this.setState(data: 'Mjhos');
        }
        render(){
          return <div>
          <button onClick={this. buttonClick.bind(this)}>Click Me!</button>
          </div>
        }
      }
      React.render(<App/>,document.getElementById('app'))
    ```
-   **V** ==> **this.setState({data: 'Mjhos'});**
    ```js
      class App extends React.Component{
        constructor(){
          super();
          this.state ={data: 'testing'};
        }
        buttonClick(){
          this.setState({data: 'Mjhos'});
        }
        render(){
          return <div>
          <button onClick={this. buttonClick.bind(this)}>Click Me!</button>
          </div>
        }
      }
      React.render(<App/>,document.getElementById('app'))
    ```

### What visual design guidelines must be used to build web UIs with ReactJs?

-   **None**
-   Material design guidelines
-   Flat design guidelines
-   Facebook design guidelines
-   Twitter design guidelines

### Which is correct function to render ReactJs component at server side as static html page?

-   **ReactDOMServer.renderToString**
-   ReactDOM.render
-   ReactDOMServer.renderToStaticMarkup
-   React.render

### How write comments in JSX code?

-   // your comment
-   `<!-- your comment -->`
-   **{/\*your comment\*/}**
-   {// your comment}
-   `{<!-- your comment -->}`
-   /*your comment*/

### Which of the following methods can be used to define any default props which can be accessed via this.props?

-   **getDefaultProps**
-   componentWillMount
-   componentDidMount
-   render

### How can you create React Component using the following code snippet?

- ```
var Component_Id = React.createClass{
render: function() {
return <div>React Component works!</div>;
}
};
React.render(
<div>
<Component_Id />
<Component_Id />
</div>,
document.getElementById('react-container')
);
```
- **V**
```
var Component_Id = React.createClass({
render: function() {
return <div>React Component works!</div>;
}
});
React.render(
<div>
<Component_Id />
<Component_Id />
</div>,
document.getElementById('react-container')
);
```
- ```
var Component_Id = React.createClass(
render: function() {
return <div>React Component works!</div>;
}
);
React.render(
<div>
<Component_Id />
<Component_Id />
</div>,
document.getElementById('react-container')
);
```
- ```
var Component_Id = React.createClass extends component ({
render: function() {
return <div>React Component works!</div>;
}
});
React.render(
<div>
<Component_Id />
<Component_Id />
</div>,
document.getElementById('react-container')
);
```
### The following examples is an email input field. How do you represent the correct code? (choose all that apply)
```
React.createElement(
"form",
null,
React.createElement("label", { htmlFor: "email" }, "Email:" ),
React.createElement("input", { type: "email", id: "email", className: "form-control-id" } )
);
```
- ```
<form>
<label htmlFor="email">Email:</label>
<input type="email" id="email" className="form-control-id" />
</form>
```
- ```
<form>
<label data="email">Email:</label>
<input type="email" id="email" element=>"form-control" />
</form>
```
- ```
<form>
<label htmlFor="email">Email:</label>
<input type="email" id="email" className="form-control-id" />
</form>
```
- **V**
```
<form>
<label for="email">Email:</label>
<input type="email" id="email" class="form-control-id" />
</form>
```

### Which validator is used to check if property value is a number?

-   **React.PropTypes.number**
-   React.PropTypes.integer
-   React.DefaultPropTypes.number
-   React.DefaultPropTypes.integer

### The state of the application is stored in the _____, from where the data then flows to the views?

-   dispatcher
-   actions
-   type
-   **stores**

### The lifecycle methods can be grouped into the following categories?
Note: There may be more than one right answer.

-   **unmounting**
-   **updating**
-   **mounting**
-   initially
-   All of the above

### How do you display JSON data in table row?

```js
  const data = [
    { product: 'iPhone4', price: 300 },
    { product: 'iPhone5', price: 400 },
    { product: 'iPhone6', price: 600 },
    { product: 'iPhone7', price: 750 },
  ];
```
```js
class App extends React.Component {
constructor(props) {
super(props);
this.state = { data };
}
render() {
return (
<div>
<div>{this.state.data(item => (
<tr>
<td>{item.product} =</td>
<td> ${item.price}</td>
</tr>
))}
</div>
</div>
);
}
}
ReactDOM.render(<App />, document.getElementById('box'));
```
- **V**
```js
class App extends React.Component {
constructor(props) {
super(props);
this.state = { data };
}
render() {
return (
<div>
<div>{this.state.data.map(item => (
<tr>
<td>{item.product} =</td>
<td> ${item.price}</td>
</tr>
))}
</div>
</div>
);
}
}
ReactDOM.render(<App />, document.getElementById('box'));
```
```js
class App extends React.Component {
constructor(props) {
super(props);
this.state = { data };
}
render() {
return (
<div>
<div>{this.state.data.map(item = (
<tr>
<td>{item.product} =</td>
<td> ${item.price}</td>
</tr>
))}
</div>
</div>
);
}
}
ReactDOM.render(<App />, document.getElementById('box'));
```
```js
class App extends React.Component {
constructor(props) {
super(props);
this.state = { data };
}
render() {
return (
<div>
<div>{this.state.data(item = (
<tr>
<td>{item.product} =</td>
<td> ${item.price}</td>
</tr>
))}
</div>
</div>
);
}
}
ReactDOM.render(<App />, document.getElementById('box'));
```

### Which of the following methods initiates custom state for the component?

-   getDefaultProps
-   **getInitialState**
-   getState
-   getDefaultState

### Which of the following code examples is correct for State object usage?

-   `this.setState(function(previousState, currentProps) {
      return {counter: previousState.counter + 1};
    });`
-   `this.state = {( firstName: ‘Michael’, lastName: ‘Chan’ )}`
-   **this.setState({someKey: ‘add new item’});**
-   `this.setState = function(previousState, currentProps) {
      return {counter: previousState.counter + 1};
    });`

### Which of the following code syntax is True in createClass?

-   -
    ```
      class MyComponent extends React.Component {
        render () {
          return <div />;
        }
    ```

-   **V**
    ```js
      var MyComponent = React.createClass({
        render: function () {
          return <div />;
        }
      });
    ```

-   -
    ```
    var MyComponent = React.createClass(
      render () {
        return <div />;
      }
    }
    ```

-   -
    ```js
      class MyComponent extends React.Component ({
        render: function () {
          return <div />;
        }
      });
    ```

### Which of the following types can be the ReactNode? (choose all that apply)
Note: There may be more than one right answer.

-   Array of React Nodes, Plain Object, Array of Strings
-   **ReactElement, String, number**
-   **Array of React Nodes**
-   Array of Numbers, Array of Plain Objects, String

### How can SyntheticEvent be stopped?

-   You can't stop it, it will be fired for all parent components
-   Return false from event handler
-   **Fire stopPropagation on event object**
-   **Fire preventDefaults on event object** ???

### Which is the correct way to add styles for react elements?

-   **V**`<p style={{color: 'red'}}>Paragraph</p>`
-   `<p this.style={{color: 'red'}}>Paragraph</p>`
-   `<p this.bind.style(this)={{color: 'red'}}>Paragraph</p>`
-   `<p stylesheet={{color: 'red'}}>Paragraph</p>`

### Which following method is used for updating the state of the component?

-   **setState()**
-   setStatus()
-   Both of the above
-   None of the above

### This getDefaultProps() method maps default values for ____ that are missing when the React component is created?

-   state
-   **props**
-   class
-   statics
-   mixins

### The defaultValue and defaultChecked props are only used during initial __ ?

-   props
-   **render**
-   state
-   constructor
-   Component

### Which of the following is correct transformation of the following JSX syntax code?

```js
  <Button type="submit">Save</Button>
```

-   `React.createElement(Button, "submit", "Save");`
-   `React.createElement(Button, "Save", { type: "submit" });`
-   `React.createElement(Button, [{ type: "submit" }], "Save");`
-   `React.createElement(Button, { type: "submit", "text": "Save" });`
-   **None of the above**

### What will happen if this code is present in ReactJs component written as ES6 class:

```js
  shouldComponentUpdate(nextProps, nextState) {
    return false;
  }
```

-   Component will not render any visuals
-   **Component will not render any changes**
-   Throw error because shouldComponentUpdate must return true at least once per lifecycle of the component
-   Display warning but will continue to work. This is useful for testing without actually rendering components.

### Which value will render nothing? (Check all that apply)

-   **null**
-   0
-   **false**
-   **undefined**
-   All of the above

### How do you add a default property to a component?

- ```js
const DefaultComp = React.createClass({
getDefaultProps() {
return {
name: 'Mike',
};
}
render() {
return (
<h1>Hello {this.props.name}</h1>
);
},
});
```
- ```js
var DefaultComp = React.createClass({
getDefaultProps : function(){
return {
name = "Mike"
}
},
render : function(){
return (
<p>Hello {this.props.name}</p>
)
}
});
```
- **V**
```js
const DefaultComp = React.createClass({
getDefaultProps() {
return {
name: 'Mike',
};
},
render() {
return (
<p>Hello {this.props.name}</p>
);
},
});
```
- ```js
const DefaultComp = React.createClass({
getDefaultProps() {
return {
name => "Mike"
};
},
render() {
return (
<h1>Hello {this.props.name}</h1>
);
},
});
```

### Which JSX syntax is incorrect?
- `<Buttons.Fab />`
- **< button>< /button >**
- `<myComponent><Button /><Button /><Button /></myComponent>`
- `<div style={{}}>hey</div>`

### Which of the following correctly explains the term "mounting"?

- A component is being inserted into the Virtual DOM.
- A component is being removed from the DOM.
- A component is being re-rendered.
- **A component is being inserted into the DOM.**

### Which of the following are mounting methods?

- componentWillUnmount, forceUpdate, componentDidMount
- getInitialState, shouldComponentUpdate, componentWillUpdate
- getInitialState, componentWillMount, componentDidMount
- forceUpdate, componentDidUpdate, componentDidMount
- **componentWillMount, componentDidMount, render**

### Which of the following are valid component life cycle events? (Check all that apply)

- **componentWillUnmount**
- componentShallUpdate
- **componentWillUpdate**
- componentUpdated

### Which of the following are valid properties of the input node in ReactJS?

- value
- type
- ref
- defaultValue
- **All of the above**

### What will be the value of 'a' in the below sample code?
`<MyTextBox a />`
- `a` will have value of `undefined`
- **`a` will have value of `true`**
- `a` will have value of `false`
- `a` will have value of `null`
- None of the above


### Is it possible to create ReactJS components without JSX?

- **Yes**
- No
- Yes, but it will require Babel included
- Only if it's functional component

### Which of the following is a correct JSX code?

- `<button onclick="activate()" />`
- `<button onclick="activate()">Activate</button>`
- **< button onClick={activate}>Activate<\button >**
- `<button onclick={activate}>Activate</button>`

### Which of the following Lifecycle Methods does React include?
Note: There may be more than one right answer.

- **ComponentWillMount**
- **ShouldComponentUpdate**
- ComponentDidUnmount
- **ComponentWillUpdate**
- All of the above

### Which of the following is true about keys in React?
Note: There may be more than one right answer.

- React keys are useful when working with dynamically created components
- **Setting the key value will keep components uniquely identified after the change**
- **React will use the key values to keep track of each element**
- If key is present, is always supplied directly to the component as property.

### Static object allows the defining of static methods and also means that these methods do not have access to or ?

- render, props
- state, class
- class, component
- **props, state**

### Which of the following method is called after getInitialState method?

- **componentWillMount**
- componentDidMount
- getDefaultProps
- render

### What is true about forceUpdate method in component?

- It will fire re-render cycle just like it happens when state updates
- **It will re-render component skipping shouldComponentUpdate event**
- The method forceUpdate doesn't exist
- None of the above

### What are the Composition Events? (choose all that apply)
Note: There may be more than one right answer.

- **onCompositionUpdate**
- **onCompositionStart**
- **onCompositionEnd**
- onCompositionStop

### Which of the following is a valid Composition Event?

- onKey
- **onCompositionUpdate**
- onclick
- onmousemove
- No correct answer

### Which statement is valid for ReactDOM.findDOMNode() function?

- It can be used anywhere inside the component to get DOM element at any time
- It's the recommended way to update DOM by calling on single element
- Can be used in class-based or functional components
- Will return false if component is not mounted yet
- **It returns the corresponding native browser DOM element**

### What is the difference between props and state?

- **State is similar to props, but it is private and fully controlled by the component.**
- Props is similar to state, but it is private and fully controlled by the component.
- State and props both are similar
- None of the above

### How can you create ReactJs component?

- With ES6 Classes if using Babel, or with JS functions
- If initial state is needed only with ES6 classes extending React.Component, otherwise — with pure JS functions or React.createClass function
- JS functions, ES6 classes extending React.Component or React.createClass function, but then you can’t defined initial state
- **JS functions, ES6 classes extending React.Component or React.createClass function**
- JS functions, ES6 classes extending React.createClass or React.Component function
- With pure JS functions

### When use React.PureComponent?

- **Instead of calling shallow compare function while counting if component should update after props or state change**
- While using ES5 and writing pure function component
- It's globally available constant to check if component is pure, used to find unoptimized components
- It's locally available constant to check if component is pure, used to find unoptimized components

### In controlled components, which is the correct way to select multiple values using the select drop-down?

-   ```js
      <select defaultValue={["lahore", "london"]}, multiple=>(true)>
        <option value="lahore">welcome lahore!</option>
        <option value="london">welcome london!</option>
        <option value="toronto">welcome toronto</option>
      </select>
    ```
-   **V**
    ```js
      <select defaultValue={["lahore", "london"]} multiple={true}>
        <option value="lahore">welcome lahore!</option>
        <option value="london">welcome london!</option>
        <option value="toronto">welcome toronto</option>
      </select>
    ```
-   ```js
      <select defaultValue={["lahore", "london"]} multiple=(true)>
        <option value="lahore">welcome lahore!</option>
        <option value="london">welcome london!</option>
        <option value="toronto">welcome toronto</option>
      </select>
    ```
-   ```js
      <select defaultValue=>{["lahore", "london"]} multiple=true>
        <option value="lahore">welcome lahore!</option>
        <option value="london">welcome london!</option>
        <option value="toronto">welcome toronto</option>
      </select>
    ```

### In Redux a store has the following responsibilities? (choose all that apply)
Note: There may be more than one right answer.

- Makes possible to unregister listeners by calling the function returned --- **???**
- **Registers new listeners with subscribe(listener)**
- Allow access to the action by exposing a setState() function
- Makes state mutations possible with state props
- **Holding application state**


### How can you set the state of a component, retrieve that state, create properties when initializing the component? I’m learning ReactJs! {this.props.name}

-   -
    ```js
      const stateComp = React.createClass({
        propTypes: {
          name: React.PropTypes.string,
        },
        getDefaultProps() {
          return {
            name: 'Mike',
          };
        },
        getInitialState() {
          return {
            value: 1,
          };
        }
        render() {
          return (
            <div>{this.state.value}</div>
          );
        },
      });
    ```
-   **V**
    ```js
      const stateComp = React.createClass({
        propTypes: {
          name: React.PropTypes.string,
        },
        getDefaultProps() {
          return {
            name: 'Mike',
          };
        },
        getInitialState() {
          return {
            value: 1,
          };
        },
        render() {
          return (
            <div>{this.state.value}</div>
          );
        },
      });
    ```
-   -
    ```js
      const stateComp = React.createClass({
        propTypes : function {
          name : React.PropTypes.string
        },
        getDefaultProps() {
          return {
            name: 'Mike',
          };
        },
        getInitialState() {
          return value : 1
        }
      },
      render() {
        return (
          <div> {this.state.value} </div>
        );
      },
      });
    ```
-   -
    ```js
      const stateComp = React.createClass({
        propTypes : function {
          name : React.PropTypes.string
        },
        getDefaultProps() {
          return {
            name: 'Mike',
          };
        },
        getInitialState() {
          return;
          1;
        }
        },
        render() {
          return (
            <div> {this.state.value} </div>
          );
        },
      });
    ```

### Which of the following will not allow an event to be accessed?

-   **Asynchronous**
-   Synchronous
-   Both of the above
-   None of the above

### What is the difference between state and props in React? (choose all that apply)

-   The state can be changed by parent Component, while props can't.
-   **The state can change inside Component, while props can't.**
-   The props can't set initial value for child components, while state can.
-   The props can get the initial value from parent Component, while state not.

### Which of the following properties are available for a wheel event? (Check all that apply)

-   **deltaMode**
-   **deltaX**
-   X
-   No such event
-   position
-   x
-   No correct answer

### Referencing context in lifecycle methods, the following lifecycle methods will receive an additional parameter in the context object? (check all that apply)

-   componentDidUpdate(nextProps, nextState, nextContext)
-   **componentWillReceiveProps(nextProps, nextContext)**
-   **componentWillUpdate(nextProps, nextState, nextContext)**
-   shouldComponentUpdate(prevProps, prevState, prevContext)

### Which of the following methods enables to set the initial state value, that is accessible inside the component via this.state?

-   **getInitialState**
-   getState
-   getDefaultProps
-   getDefaultState

### Lifecycle methods will receive context and SETSTATE() TRIGGERS AN UPDATE as follows? (choose all that apply)
  Note: There may be more than one right answer.

-   **shouldComponentUpdate**
-   componentWillMount
-   **componentWillReceiveProps**
-   componentWillUnmount

### To store in Redux, a store is created by passing the reducer to a helper function called?

-   dispatch(action)
-   subscribe(listener)
-   reducer composition()
-   **None of the above**

### Which of the following functions belong to ReactDOM? (Check all that apply)
-   **render()**
-   renders()
-   getElementById()
-   **findDOMNode()**
-   All of the above


### What is true about context inside a component?
-   Context is no longer available anywhere in ReactJs app
-   **nextContext can be accessed at shouldComponentUpdate**
-   Context is not available in the constructor
-   None of the above

### How can you stop event propagation inside event handler? (Check all that apply)
-   Return false
-   **Use `event.stopPropagation()`**
-   Use `event.preventDefault()`
-   Return true
-   None of the above
