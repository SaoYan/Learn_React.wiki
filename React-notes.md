- [0. Resources](#0-resources)
- [1. Basis](#1-basis)
  - [1.1 Two ways of creating component](#11-two-ways-of-creating-component)
  - [1.2 props & children prop](#12-props--children-prop)
  - [1.3 state](#13-state)
  - [1.4 Handling events](#14-handling-events)
    - [1.4.1 Passing arguments to event handler](#141-passing-arguments-to-event-handler)
    - [1.4.2 Event pooling](#142-event-pooling)
  - [1.5. Conditional rendering](#15-conditional-rendering)
    - [1.5.1 Using conditional expression](#151-using-conditional-expression)
    - [1.5.2 In real "JS way"](#152-in-real-js-way)
  - [1.6 Lists](#16-lists)
    - [1.6.1 Rendering a list of components](#161-rendering-a-list-of-components)
    - [1.6.2 Manipulating list](#162-manipulating-list)
    - [1.6.3 List and key](#163-list-and-key)
    - [1.6.4 Manipulating list item dynamically](#164-manipulating-list-item-dynamically)
- [2 Styling](#2-styling)
  - [2.1 Inline styling](#21-inline-styling)
  - [2.2 Dynamic className](#22-dynamic-classname)
  - [2.3 Radium](#23-radium)
  - [2.4 styled-components](#24-styled-components)
    - [2.4.1 Basic usage](#241-basic-usage)
    - [2.4.2 Dynamic style with styled-components](#242-dynamic-style-with-styled-components)
  - [2.5 CSS modules](#25-css-modules)
- [3 Animation in React Apps](#3-animation-in-react-apps)
- [4 Components - advanced topics](#4-components---advanced-topics)
  - [4.1 Component Lifecycle](#41-component-lifecycle)
    - [4.1.1 Mount](#411-mount)
    - [4.1.2 Update](#412-update)
    - [4.1.3 Unmount](#413-unmount)
    - [4.1.4 Error handling](#414-error-handling)
  - [4.2 useEffect() hook](#42-useeffect-hook)
    - [4.2.1 Effects are deferred](#421-effects-are-deferred)
    - [4.2.2 Conditionally firing an effect](#422-conditionally-firing-an-effect)
    - [4.2.3 Cleaning up an effect](#423-cleaning-up-an-effect)
  - [4.3 Performance optimization](#43-performance-optimization)
    - [4.3.1 For class components](#431-for-class-components)
    - [4.3.2 For functional components](#432-for-functional-components)
  - [4.4 Higher-order component](#44-higher-order-component)
    - [4.4.1 React.Fragment](#441-reactfragment)
  - [4.5 More about state](#45-more-about-state)
  - [4.6 PropTypes](#46-proptypes)
  - [4.7 Refs](#47-refs)
    - [4.7.1 In class components](#471-in-class-components)
    - [4.7.2 In functional components](#472-in-functional-components)
    - [4.7.3 Forwarding refs](#473-forwarding-refs)
  - [4.8 Context](#48-context)
    - [4.8.1 Context.Provider & Context.Consumer](#481-contextprovider--contextconsumer)
    - [4.8.2 Referring to context in class components](#482-referring-to-context-in-class-components)
    - [4.8.3 Referring to context in functional components](#483-referring-to-context-in-functional-components)
  - [4.9 Render props](#49-render-props)
- [5. Some summary](#5-some-summary)
  - [5.1 Cross-Cutting Concerns](#51-cross-cutting-concerns)
- [6. Third-party tools](#6-third-party-tools)
  - [6.1 HTTP requests](#61-http-requests)
  - [6.2 react-router](#62-react-router)
    - [6.2.1 Basic usage](#621-basic-usage)
    - [6.2.2 Routing-related props](#622-routing-related-props)
    - [6.2.3 withRouter](#623-withrouter)
    - [6.2.4 Pass paramsters](#624-pass-paramsters)
      - [6.2.4.1 Route parameters](#6241-route-parameters)
      - [6.2.4.2 Query paramsters](#6242-query-paramsters)
      - [6.2.4.3 Fragment](#6243-fragment)
    - [6.2.5 Navigating by push to history](#625-navigating-by-push-to-history)
    - [6.2.6 Redirecting](#626-redirecting)
    - [6.2.7 Lazy loading](#627-lazy-loading)
      - [6.2.7.1 Basic code splitting](#6271-basic-code-splitting)
      - [6.2.7.2 React.lazy and Suspense](#6272-reactlazy-and-suspense)
  - [6.3 Styling](#63-styling)
  - [6.4 Form validation](#64-form-validation)
  - [6.5 Code splitting](#65-code-splitting)
  - [6.5 Redux](#65-redux)
    - [6.5.0 Take-away](#650-take-away)
    - [6.5.1 Basis](#651-basis)
    - [6.5.2 Middleware](#652-middleware)
    - [6.5.3 Async actions](#653-async-actions)
  - [6.6 Unit test](#66-unit-test)
  - [6.7 Frameworks built upon React](#67-frameworks-built-upon-react)
- [7. Deployment](#7-deployment)

# 0. Resources  

Udemy course: [React - the complete guide](https://www.udemy.com/course/react-the-complete-guide-incl-redux/)  

You may be curious about...  
* [Javascript - the tricky parts](https://academind.com/learn/javascript/tricky-parts/)  
* [Angular vs React vs Vue](https://academind.com/learn/angular/angular-vs-react-vs-vue-my-thoughts/)  

Best practices:  
* [Airbnb React style guide](https://github.com/airbnb/javascript/tree/master/react)  
* [Redux style guide](https://redux.js.org/style-guide/style-guide)  
* [Configure redux store](https://redux.js.org/recipes/configuring-your-store#simplifying-setup-with-redux-toolkit)  
* [Normalizing state shape](https://redux.js.org/recipes/structuring-reducers/normalizing-state-shape)  
* [The Fault in Our Tolerance: Accounting for Failures in React](https://aweary.dev/fault-tolerance-react/)  

About JSON Web Tokens (JWT):  
* [Token Based Authentication for Single Page Apps (SPAs)](https://stormpath.com/blog/token-auth-spa)  
* [Angular Security - Authentication With JSON Web Tokens (JWT): The Complete Guide](https://blog.angular-university.io/angular-jwt-authentication/)  

Some online tools, playground, and resources:  
* [Codepen - online web dev playground](https://codepen.io)  
* [JSbin - online JS playground](https://jsbin.com)  
* [JSON placeholder - fake Online REST API for testing and prototyping](https://jsonplaceholder.typicode.com)  
* [React Roekct - React sample projects](https://react.rocks)  

# 1. Basis 

## 1.1 Two ways of creating component  

* function

```
function Com(props) {
  return (
    // JSX
  );
}
```

can be arrow function:  
```
const Com = (props) => {
  return (
    // JSX
  );
};
```

* class

```
class Com extends Component {
  render() {
    return (
      // JSX
    );
  }
}
```

## 1.2 props & children prop  

Component definition:  

```
const Person = (props) => {
    return (
        <div className="Person">
            <p>I'm {props.name}.</p>
            <p>My age is {props.age}</p>
            <p>{props.children}</p> 
        </div>
    );
};
```

JSX:  

```
<Person name="Harry" age="20"> My hobby: photography </Person>
<Person name="Tom" age="24" />
```

`{props.children}` will display "My hobby: photography" for Harry and display nothing for Tom.  

## 1.3 state  

* `props` are variables passed from outside of the component; `state` is maintained inside the component  
* Changes to either state or props trigger re-render.  

**Manipulating state**  

* In class component: using [`setState()`](https://reactjs.org/docs/react-component.html#setstate)  
* In function component (feature since v16.8): using [`useState()`](https://reactjs.org/docs/hooks-reference.html#usestate), one of the [React hooks.](https://reactjs.org/docs/hooks-intro.html)  

## 1.4 Handling events  

[Supported events in React](https://reactjs.org/docs/events.html#supported-events)  

### 1.4.1 Passing arguments to event handler  

(In the following examples, suppose `id` is some defined value.)

* Using binding  

```
<button onClick={this.deleteRow.bind(this, id)}>Delete Row</button>
```

* Using arrow function  

```
<button onClick={() => this.deleteRow(id)}>Delete Row</button>
```

### 1.4.2 Event pooling  

> The `SyntheticEvent` is pooled. This means that the `SyntheticEvent` object will be reused and all properties will be nullified after the event callback has been invoked. This is for performance reasons. As such, **you cannot access the event in an asynchronous way**. For example, referring to `event.target` within `this.setState()` will get you a *null* value.  

## 1.5. Conditional rendering  

[React doc: conditional rendering](https://reactjs.org/docs/conditional-rendering.html)  

### 1.5.1 Using conditional expression  

```
{ this.state.showPersons ?
    <div>
        <Person
        name={this.state.persons[0].name}
        age={this.state.persons[0].age}
        >
            My hobby is photography.
        </Person>
        <Person
            name={this.state.persons[1].name}
            age={this.state.persons[1].age}
        />
    </div> : null
}
```

Disadvantage: JSX code can be really hard to read when complex nested conditions are used.  

### 1.5.2 In real "JS way"  

```
let personComponents = null;
if (this.state.showPersons) {
    personComponents = (
        <div>
            <Person
            name={this.state.persons[0].name}
            age={this.state.persons[0].age}
            >
                My hobby is photography.
            </Person>
            <Person
                name={this.state.persons[1].name}
                age={this.state.persons[1].age}
            />
        </div>
    );
}

return (
    {personComponents}
);
```

## 1.6 Lists  

### 1.6.1 Rendering a list of components    

(not 100% correct; should add key, see sec 2.2.3)  

```
<div className="persons">
    {this.state.persons.map((person) => {
        return (
            <Person
                name={person.name}
                age={person.age}
            />
        );
    })}
</div>
```

### 1.6.2 Manipulating list  

```
deletePersonHandler = (indexToDel) => {
    this.setState((prevState) => {
        const persons = [...prevState.persons];
        persons.splice(indexToDel, 1);
        return {
            persons: persons
        };
    });
};
```

Note:  
* **State must be updated in an imutable way!** That is, the original state must not be changed. Always build a new state (a new object, not a reference of the original state).  
* It's wrong to return `persons: persons.splice(indexToDel, 1)` because `splice()` doesn't return the updated array, but an array containing the deleted elements.  
* [Here are some examples of managing state with arrays.](https://www.robinwieruch.de/react-state-array-add-update-remove)  

### 1.6.3 List and key  

[React doc: keys](https://reactjs.org/docs/lists-and-keys.html#keys)  

Keys help React identify which items have changed, are added, or are removed.  
* Keys only make sense in the context of the surrounding array.  
* Keys used within arrays should be unique among their siblings. However they don’t need to be globally unique.  

Re-writing the code snippet in sec 2.2.1:  

```
<div className="persons">
    {this.state.persons.map((person) => {
        return (
            <Person
                key={person.id}
                name={person.name}
                age={person.age}
            />
        );
    })}
</div>
```

### 1.6.4 Manipulating list item dynamically  

Using the key, we can identify which component to manipulate.  

```
changeNameHandler = (event, id) => {
    const newName = event.target.value;

    this.setState((prevState) => {
        const personToChangeIndex = prevState.persons.findIndex((person) => {
            return person.id === id;
        });
        const newPerson = {
            ...prevState.persons[personToChangeIndex] // cannot directly mutate prevState!
        };
        newPerson.name = newName;

        const newPersons = [...prevState.persons];
        newPersons[personToChangeIndex] = newPerson;

        return {
            persons: newPersons
        };
    });
};


... ...

<Person
    key={person.id}
    name={person.name}
    age={person.age}
    onChangeHandler={(event) => this.changeNameHandler(event, person.id)}
/>
```

# 2 Styling  

## 2.1 Inline styling  

```
const buttonStyle = {
    backgroundColor: "white",
    font: "inherit",
    border: "1px solid blud",
    padding: "8px",
    cursor: "pointer"
};

... ... 

<button style={buttonStyle} > A button </button>
```

Note:
* In css the naming syntax is `background-color`, while in JSX it's `backgroundColor`.  
* Styles can be adjusted dynamically by manipulating the corresponding object `buttonStyle`.  

## 2.2 Dynamic className  

Suposse in CSS we have:  

```
.class1 {
  ...
}

.class2 {
  ...
}
```

In JSX, by setting the component's `className="class1 class2"` (with space being the separator), its style will be the combination of the two classes.  

Using this feature, we can set the `className` dynamically. For example:  

```
const classes = [];
if (xxx) {
  classes.push("class1");
}
if (xxx) {
  classes.push("class2");
}

const className = classes.join(" ");

... ...

<someComponent className={className}/>
```

## 2.3 Radium  

Radium is a third-party library that allows us to use inline styling with selectors and media queries, just like in CSS.  

```
import Radium from "radium"

// component definition code

// wrapping the component
export default Radium(ComponentName);
```

* Selector  

```
const style = {
  xxx,
  ":hover": {
    xxx
  }
}
```

* Media queries  

Whening using media queries with Radium, we need to wrap the entire component with `StyleRoot`:  

```
import { StyleRoot } from "radium";  

... ... 

// wrapping the entire JSX with <StyleRoot></StyleRoot>
const Com = () => {
  return (
    <StyleRoot>
      <div>
        ... ...
      </div>
    </StyleRoot>
  );
}
```

Inline style definition:  

```
const style = {
  xxx,
  "@media (min-width: 500px)": {
    xxx
  }
}
```

## 2.4 styled-components  

### 2.4.1 Basic usage  

```
import styled from "styled-components";

const Button = styled.button`
    background-color: gray;
    &:hover {
        background-color: light-gray
    }
`;

... ...

<Button>A button</Button>
```

### 2.4.2 Dynamic style with styled-components  

Passing `props` to the styled components.  

```
const Button = styled.button`
    background-color: ${props => props.alt ? "balck" : "white"};
    &:hover {
        background-color: light-gray
    }
`;

<Button alt={someValue} >A button</Button>
```

## 2.5 CSS modules  

CSS classes have global scopes. In order to specify a local scope, we can use inline styling, Radium, or styled-components. However, what if we want to keep our JS code clean and stick to separate CSS files? **CSS modules** is the right choice.  

[CSS modules - what is it and why we need it?](https://css-tricks.com/css-modules-part-1-need/)  

**CSS modules + React**  

Create React App supports CSS moudles.  

[Create React App doc: adding a CSS modules stylesheet](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet/)  

Key points:  
* assuming that the project is created using create-react-app with react-scripts@2.0.0 and higher  
* CSS file naming: {name}.module.css  

# 3 Animation in React Apps  



# 4 Components - advanced topics  

## 4.1 Component Lifecycle  

[React doc: lifecycle](https://reactjs.org/docs/react-component.html#the-component-lifecycle)  

### 4.1.1 Mount  

[Cheat sheet](assets/cheet_sheets/component-lifecycle-mount.pdf)  

### 4.1.2 Update  

[Cheat sheet](assets/cheet_sheets/component-lifecycle–update.pdf)  

Note: In fact, we can update state in `componentDidUpdate()`, but make sure to do it right:  

> You may call `setState()` immediately in `componentDidUpdate()` (or async such as in the `then` block of an HTTP request) but note that it must be wrapped in a condition to prevent infinite loop.  

Example: In a component displaying user's info according to the passed user id `props.id`, whenever a new id is passed, a re-render is triggered which updates some user info stored in the state. In `componentDidUpdate()`, the state is updated according to the new `props.id`, and **another re-render is trigger** because of the update of the state. This time you'd prevent infinite render.  

```
componentDidUpdate(prevProps) {
  if (this.props.id !== prevProps.match.id) {
    // update state
  }
}
```

### 4.1.3 Unmount  

`componentWillUnmount()` is called when a component is being removed from the DOM. This is used to do some clean-up work.  

### 4.1.4 Error handling  

[React doc: error boundaries](https://reactjs.org/docs/error-boundaries.html)  

These methods are called (in order) when there is an error: `static getDerivedStateFromError()`, `componentDidCatch()`.  

Not all kind of errors are handled. See the online doc for details.  

## 4.2 useEffect() hook  

[React doc: using the effect hook](https://reactjs.org/docs/hooks-effect.html)  
[API reference: useEffect](https://reactjs.org/docs/hooks-reference.html#useeffect)  

> You can think of `useEffect` Hook as `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` combined.  

```
useEffect(() => {
  // effect code:
  // mutations, subscriptions, timers, logging, and other side effects 
});
```

### 4.2.1 Effects are deferred  

> Unlike `componentDidMount` and `componentDidUpdate`, the function passed to `useEffect` fires **after layout and paint, during a deferred event**. This makes it suitable for the many common side effects, like setting up subscriptions and event handlers, because most types of work shouldn’t block the browser from updating the screen.  


> Although `useEffect` is deferred until after the browser has painted, it’s **guaranteed to fire before any new renders**.  

> If you don't want the effects to be deferred, use the hook `useLayoutEffect`, which has the same signature as `useEffect`. The only difference is that updates scheduled inside `useLayoutEffect` will be flushed synchronously, before the browser has a chance to paint.  

### 4.2.2 Conditionally firing an effect  

[React doc: conditionally firing an effect](https://reactjs.org/docs/hooks-reference.html#conditionally-firing-an-effect)  

> By default, effects run after every completed render, but you can choose to fire them only when certain values have changed. To implement this, pass a second argument to `useEffect` that is the array of values that the effect depends on.  

Example:  

```
useEffect(() => {
  // effect code:
  // mutations, subscriptions, timers, logging, and other side effects 
}, [props.someVar]);
```

Only the change of `props.someVar` will trigger this effect.  

If the second argument is an empty array, the effect will run only once (on mount).  

### 4.2.3 Cleaning up an effect  

> The function passed to `useEffect` may return a clean-up function. The clean-up function runs before the component is removed from the UI to prevent memory leaks. Additionally, if a component renders multiple times, the previous effect is cleaned up before executing the next effect.  

> If an empty array is passed to `useEffect` as the second argument, the clean-up function will only run once (on unmount).  

## 4.3 Performance optimization  

[React doc: optimizing performance](https://reactjs.org/docs/optimizing-performance.html)  

### 4.3.1 For class components  

[React doc: avoid reconciliation](https://reactjs.org/docs/optimizing-performance.html#avoid-reconciliation)  

> If you know that in some situations your component doesn’t need to update, you can return false from `shouldComponentUpdate()` instead, to skip the whole rendering process, including calling `render()` on this component and below.  

You can also consider inheriting from `React.PureComponent`.  

> `React.PureComponent` is similar to`React.Component`. The difference between them is that `React.PureComponent` implements `shouldComponentUpdate()` implicitly with a **shallow prop and state comparison**. If your React component’s `render()` function renders the same result given the same props and state, you can use `React.PureComponent` for a performance boost in some cases.  

Note: Don't overuse `shouldComponentUpdate()` of `React.PureComponent`. Remember that executing the comparison takes time.  

### 4.3.2 For functional components  

[React doc: React.memo](https://reactjs.org/docs/react-api.html#reactmemo)  

## 4.4 Higher-order component  

[React doc: higher-order components](https://reactjs.org/docs/higher-order-components.html)  

### 4.4.1 React.Fragment  

[React doc: Fragment](https://reactjs.org/docs/fragments.html)  

> A common pattern in React is for a component to return multiple elements. Fragments let you group a list of children without adding extra nodes to the DOM.  

## 4.5 More about state  

> `setState()` does not always immediately update the component. It may batch or defer the update until later. This makes reading `this.state` right after calling `setState()` a potential pitfall. Instead, use `componentDidUpdate` or a callback (setState(updater, **callback**)), either of which are guaranteed to fire after the update has been applied.   

> If you need to set the state based on the previous state, use an updater (setState(**updater**, callback)), which is a function: `(prevState, props) => { /*update state based on the old state*/ }`   

More discussions:  

* [Why is setState() async?](https://github.com/facebook/react/issues/11527#issuecomment-360199710)  
* [Does React keep the order for state updates?](https://stackoverflow.com/a/48610973)  

## 4.6 PropTypes  

[React doc: typechecking with PropTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)  

## 4.7 Refs  

[React doc: Refs and the DOM](https://reactjs.org/docs/refs-and-the-dom.html)  

### 4.7.1 In class components  

Take an \<input\> element for example:  

```
class Com extends Components {
  constructor(props) {
    super(props);
    this.inputElement = React.createRef();
  }

  componentDidMount() {
    this.input.inputElement.current.focus();
  }

  render() {
    return (
      <input type="text" ref={this.inputElement}>
    );
  }
}
```

### 4.7.2 In functional components  

```
const Com = () => {
  const inputElement = useRef();

  useEffect(() => {
      inputElement.current.focus();
  });

  return (
    <input type="text" ref={inputElement}>
  );
};
```

### 4.7.3 Forwarding refs  

[React doc: forwarding refs](https://reactjs.org/docs/forwarding-refs.html)  

On use-case example: [refs aren't passed through HOC](https://reactjs.org/docs/higher-order-components.html#refs-arent-passed-through).  

## 4.8 Context  

[React doc: context](https://reactjs.org/docs/context.html)  
[React API: useContext()](https://reactjs.org/docs/hooks-reference.html#usecontext)  

> Context provides a way to pass data through the component tree without having to pass props down manually at every level.  

> Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language.  

> Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult. If you only want to avoid passing some props through many levels, [consider using component composition.](https://reactjs.org/docs/context.html#before-you-use-context)  

### 4.8.1 Context.Provider & Context.Consumer  

Suppose we've defined a context as:  

```
const MyContex = React.createContext({key: "defaultValue"});
```

Suppose component A renders B, B renders C, C renders D, and D uses the context value.  

Use the top level component (A) as the provider:  

```
<MyContext.Provider value={{key: "setSomeValue"}}>
  // JSX: component A
</MyContext.Provider>
```

Note: it is a good pratice to let *setSomeValue* be based on the state. [Read this.](https://reactjs.org/docs/context.html#caveats)  

D is the comsumer:  

```
<MyContext.Consumer>
  (context) => {
    // JSX: component D
    // based on the context value: context.key
  }
</MyContext.Consumer>
```

### 4.8.2 Referring to context in class components  

`Provider` and `Consumer` only allows us to use context values with JSX elements.  

The static property `contextType` allows us to refer to the context value inside class components (anywhere when we need to use context value, not just the JSX.)  

Suppose `MyContext` has been defined and imported.  

```
class Com extends Component {
  static contextType = ThemeContext;

  componentDidMount() {
    // may execute some logic based on this.context
  }
}
```

### 4.8.3 Referring to context in functional components  

```
const ctx = useContext(MyContext);

// may use ctx
```

> The current context value is determined by the value prop of the nearest \<MyContext.Provider\> above the calling component in the tree.  

> When the nearest \<MyContext.Provider\> above the component updates, this Hook will trigger a rerender with the latest context value passed to that MyContext provider.  

> useContext(MyContext) only lets you read the context and subscribe to its changes. You still need a \<MyContext.Provider\> above in the tree to provide the value for this context.  

> A component calling useContext will always re-render when the context value changes. If re-rendering the component is expensive, [consider doing some optimization](https://github.com/facebook/react/issues/15156#issuecomment-474590693).  

## 4.9 Render props  

[React doc: render props](https://reactjs.org/docs/render-props.html)  

# 5. Some summary  

## 5.1 Cross-Cutting Concerns  

Every modern web application probably has some kind of variables or objects that need to be used somewhere inside the application (e.g. authentication info, (dark/light) theme, etc.). It doesn't make sense to store them in state and pass the value all the way from the top level to the component that consumes the value.  

There are several useful features for this:  

* [Context](https://reactjs.org/docs/context.html): Context is some data that can be considered “global” for a tree of React components and would be consumed by multiple components. (examples: the current authenticated user, theme, preferred language)   
* [Higher-Order Components(HOC)](https://reactjs.org/docs/higher-order-components.html#use-hocs-for-cross-cutting-concerns): HOC provides a way of sharing code for component definition.  
* [Render Props](https://reactjs.org/docs/render-props.html#use-render-props-for-cross-cutting-concerns): Render props allows us to share the state or behavior that one component encapsulates to other components that need that same state.  

[Here is a simple demo for HOC + render props](https://github.com/SaoYan/Learning_Fullstack/tree/master/React/demo-hoc-renderprops)  

# 6. Third-party tools  

## 6.1 HTTP requests  

[axios](https://github.com/axios/axios) is a Promise based HTTP client for the browser and node.js.  

* [examples](https://github.com/axios/axios#example)  
* [API reference](https://github.com/axios/axios#axios-api)  
* [request config](https://github.com/axios/axios#request-config)  
* [response schema](https://github.com/axios/axios#response-schema)  
* [interceptors](https://github.com/axios/axios#interceptors)  
* [global defaults](https://github.com/axios/axios#global-axios-defaults)  
* [axios instance](https://github.com/axios/axios#custom-instance-defaults)  

## 6.2 react-router  

### 6.2.1 Basic usage  

1. Wrapping the highest-level component with [`<BrowserRouter>`](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/BrowserRouter.md).  
2. Setting up routing in any lower-level components  
  * set up navigation links using [`<Link>`](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/Link.md) or [`<NavLink>`](https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/NavLink.md).
  * set up routing "pages" using [`<Route>`](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/Route.md).  
3. Multiple `<Route>` can be wrapped by [`<Switch>`](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/Switch.md) so that only the first match will be rendered. (By default, all matched route will be rendered.)  

One example (some lower level component):

```
import { Route, NavLink } from "react-router-dom";

... ...

<div>
  <header>
    <nav>
      <ul>
        <li>
          <NavLink exact to="/">Home</NavLink>
        </li>
        <li>
          <NavLink exact to="/new-post">New Post</NavLink>
        </li>
      </ul>
    </nav>
  </header>
  <Route
    exact
    path="/"
    component={Posts}
  />
  <Route 
    path="/new-post"
    component={NewPost}
  />
</div>
```

* Use `<Link>` or `<NavLink>` rather than `<a>` to prevent refreshing the entire APP (refreshing will cause loss of all internal state).  
* `<NavLink>`  
  * By default, `<NavLink>` will set `className` of the current active navigation item (`<li>`) to "active", so that we can set up some style in CSS.  
  * You can also overwrite the default class name by setting the prop `activeClassName`.  
  * You can use dynamic inline styling by setting the prop `activeStyle`.  
* When the `exact` prop is set to true, react-router will only match the exact same path. Otherwise, all paths whose prefix is the same as the given path is matched.  

### 6.2.2 Routing-related props  

![](assets/images/routing-related-props.png)  

* [history](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/history.md)  
* [location](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/location.md)  
* [match](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/match.md)    

### 6.2.3 withRouter  

[doc: withRouter](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/withRouter.md)  

> You can get access to the `history` object's properties and the closest `<Route>`'s `match` property via the `withRouter` higher-order component. `withRouter` will pass updated `match`, `location`, and `history` props to the wrapped component whenever it renders.  

### 6.2.4 Pass paramsters  

#### 6.2.4.1 Route parameters  

You can set up route parameters by:  

```
<Route
  path="/my-path/:my-param"
  component={MyComponent}
>
```

and pass the parameter by:  

```
<Link to="/my-path/my-value">Somewhere</Link>
```

You can access the route parameters within `MyComponent` via `props.match.params.my-param`. In the above example, the value of `props.match.params.my-param` is "my-value";

#### 6.2.4.2 Query paramsters  

You can pass query (search) parameters by:  

```
<Link to="/my-path?start=5">Somewhere</Link>
```

or

```
<Link 
  to={‌{
    pathname: "/my-path",
    search: "?start=5"
  }}
>
  Somewhere
</Link>
```

When accessing the parameter via `props.location.search`, we get "?start=5". How can we get the exact key-value pair ("start", "5")?  

```
const query = new URLSearchParams(this.props.location.search);
for (let param of query.entries()) {
  console.log(param); // yields ["start", "5"]
}
```

#### 6.2.4.3 Fragment  

You can pass fragment by:  

```
<Link to="/my-path#my-position">Somewhere</Link>
```

or

```
<Link 
  to={‌{
    pathname: "/my-path",
    hash: "my-position"
  }}
>
  Somewhere
</Link>
```

The fragment parameter can be accessed via `props.location.hash`.  

### 6.2.5 Navigating by push to history  

Case study: navigating when we click some component.  

Of course it fine to wrap the component with `<Link>` or `<NavLink>`, but there are cases where this is not a good solution. For example, on clicking, we want the navigation to happen after we get some HTTP response. In this case, we can do the navigation in the `onClick` handler.  

```
const handler = () => {
  this.props.history.push({pathname: "my-path"});
}
```

### 6.2.6 Redirecting  

[doc: Redirect](https://github.com/ReactTraining/react-router/blob/master/packages/react-router/docs/api/Redirect.md)  

Note: Redirecting will replace the current page, so that the current page won't be in the history stak. For example, from page A we navigate to page B, then redirect to page C, when we go back to the "previous" page, we will go to A rather than B.  

There are two ways to push to the history instead of replacing the page.  

1. Do not use redirecting. Do `this.props.push()`  
2. Set `push` props to true: `<Redirect from="from-path" push to="to-path" />`  

### 6.2.7 Lazy loading  

In a big APP, the user may only visits some of the pages. We can save the bundle file size by downloading the code when needed.  

#### 6.2.7.1 Basic code splitting  

[Create React APP - Code Splitting](https://create-react-app.dev/docs/code-splitting/)  

We can wrapp the code splitting in a higher order component:

```
import React, { Component } from "react";

const withCodeSplitting = (importComponent) => {
    return class extends Component {
        state = {
            component: null
        };

        componentDidMount() {
            importComponent()
                .then((cmp) => {
                    this.setState({
                        component: cmp.default
                    });
                })
        }

        render() {
            const Com = this.state.component;
            return Com ? <Com {...this.props}/> : null;
        }
    }
};

export default withCodeSplitting;
```

When import some components that we wish to lazy load, instead of doing `import Cmp from "./Cpm"`, do `const Cpm = withCodeSplitting(() => import("./Cmp"))`.  

#### 6.2.7.2 React.lazy and Suspense  

[React doc: React.lazy](https://reactjs.org/docs/code-splitting.html#reactlazy)  
[React doc: Suspense](https://reactjs.org/docs/concurrent-mode-suspense.html)  

When impoting, using React.lazy: `const Cmp = React.lazy(() => import("./Cmp"))`.

The lazy component should then be rendered inside a `<Suspense>` component, which allows us to show some fallback content (such as a loading indicator) while we’re waiting for the lazy component to load.  

```
<Suspense fallback={<div>Loading...</div>}>
  <LazyComponent />
</Suspense>
```

Note: You can wrap multiple lazy components with a single `<Suspense>` component, so that you don't need to write several separate `<Suspense>`. For example, you can wrap all the route "pages" with `<Suspense>`.  

```
import React, { Suspense } from "react";

const OneComponent = React.lazy(() => import("./OneComponent"));
const OtherComponent = React.lazy(() => import("./OtherComponent"));
const AnotherComponent = React.lazy(() => import("./AnotherComponent"));

function MyComponent() {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <section>
          <OneComponent />
          <OtherComponent />
          <AnotherComponent />
        </section>
      </Suspense>
    </div>
  );
}
```

> React.lazy and Suspense are not yet available for server-side rendering. If you want to do code-splitting in a server rendered app, we recommend [Loadable Components](https://github.com/gregberge/loadable-components). It has a nice [guide for bundle splitting with server-side rendering](https://loadable-components.com/docs/server-side-rendering/).  

## 6.3 Styling  

* [Radium](https://github.com/FormidableLabs/radium)  
* [styled-components](https://styled-components.com)  

## 6.4 Form validation  

For general JS object validation purpose:  
* [validation.js](https://github.com/ansman/validate.js)  

Specifically for React form validation:  
* [formsy-react](https://github.com/formsy/formsy-react/)  
* [33 validation examples](https://react.rocks/tag/Validation)  

## 6.5 Code splitting  

* [loadable-components](https://github.com/gregberge/loadable-components)  

## 6.5 Redux  

### 6.5.0 Take-away  

* Useful tools for Redux  
  * [immer: immutable state manipulation](https://github.com/immerjs/immer)  
  * [Redux toolkit](https://redux-toolkit.js.org)  
  * [Redux DevTools browser extension](https://github.com/zalmoxisus/redux-devtools-extension)  
  * [Redux-batch: enhance your Redux store to support batched actions](https://github.com/manaflair/redux-batch)  
  * [redux-thunk](https://github.com/reduxjs/redux-thunk)  

* React+Redux: Best practices  
  * Starting new apps by using the official Redux+JS template for Create React App, which takes advantage of Redux Toolkit and React Redux's integration with React components: `npx create-react-app my-app --template redux`  
  * Using Redux Toolkit for development. [Redux Toolkit API reference](https://redux-toolkit.js.org/api/configureStore)  

### 6.5.1 Basis  

![](assets/images/redux-dataflow.png)  

Whether to use Redux?  
![](assets/images/redux-use-or-not.png)  

### 6.5.2 Middleware  

[Redux doc - Middleware](https://redux.js.org/advanced/middleware)  

### 6.5.3 Async actions  

[Here are some solutions for writing async actions](https://stackoverflow.com/questions/35411423/how-to-dispatch-a-redux-action-with-a-timeout/35415559#35415559). One of them is to use [redux-thunk](https://github.com/reduxjs/redux-thunk). 

redux-thunk has been integrated into Redux Toolkit: [`createAsyncThunk()`](https://redux-toolkit.js.org/api/createAsyncThunk)  

## 6.6 Unit test  

* [Jest](https://github.com/facebook/jest)  
* [Enzyme](https://github.com/enzymejs/enzyme)  
* [react-testing-library](https://github.com/testing-library/react-testing-library)  
* [react-hooks-testing-library](https://github.com/testing-library/react-hooks-testing-library)  

## 6.7 Frameworks built upon React  

* [Next.js](https://nextjs.org)  
* [Gatsby](https://www.gatsbyjs.org)  

# 7. Deployment  

[Create React App - Deployment](https://create-react-app.dev/docs/deployment/)  

![](assets/images/deployment_steps.png)  