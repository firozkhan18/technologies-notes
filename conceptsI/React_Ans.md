# React Interview Questions and Answers – Complete Guide

Here is a beginner-to-advanced React interview preparation guide covering all 55 questions, with simple explanations and practical examples. The answers are written in an easy-to-understand way so you can explain them confidently in interviews.

# 1. React Basic Interview Questions

### 1. What is React, and why do we use it?

React is an open-source JavaScript library used to build user interfaces, especially single-page applications (SPAs).

We use React because:

- It allows us to create reusable components.
- It makes UI development easier.
- It uses a Virtual DOM for efficient updates.
- It supports one-way data flow.
- It provides Hooks for managing state and side effects.

### 2. What are the main features of React?

The main features are:

- Component-based architecture: UI is divided into reusable components.
- Virtual DOM: Helps update the UI efficiently.
- JSX: Allows us to write HTML-like syntax in JavaScript.
- One-way data binding: Data flows from parent to child.
- Hooks: Help manage state and lifecycle-related behavior.
- Declarative UI: We describe what the UI should look like.

### 3. What is the difference between React and JavaScript?

| React | JavaScript |
| --- | --- |
| JavaScript library | Programming language |
| Used to build user interfaces | Used to build logic and functionality |
| Supports components | Does not provide React-style components by default |
| Uses JSX | Uses standard JavaScript syntax |
| Provides Hooks | Does not have React Hooks |

Example: JavaScript is the language, and React is a library built using JavaScript.

### 4. What is JSX? Can we use React without JSX?

JSX stands for JavaScript XML.

It allows us to write HTML-like code inside JavaScript.

Example:

jsx

```jsx
function App() {
  return <h1>Hello React!</h1>;
}
```

Yes, we can use React without JSX by using `React.createElement()`.

Example:

jsx

```jsx
function App() {
  return React.createElement(
    "h1",
    null,
    "Hello React!"
  );
}
```

JSX is easier to read and write.

### 5. What is the Virtual DOM?

The Virtual DOM is a lightweight, in-memory representation of the real DOM.

React uses it to calculate UI changes before updating the browser DOM.

### 6. How does the Virtual DOM work?

The process works in three steps:

1. React creates a Virtual DOM representation.
2. When state or props change, React creates a new representation.
3. React compares the new and previous representations and updates the necessary parts of the real DOM.

This comparison process is called reconciliation.

### 7. What is the difference between Virtual DOM and Real DOM?

| Virtual DOM | Real DOM |
| --- | --- |
| In-memory representation | Actual browser DOM |
| Managed by React | Managed by the browser |
| Reconciliation calculates changes | Updates are applied to actual elements |
| Lightweight representation | Represents the actual document |
| Helps React optimize UI updates | Direct manipulation can be expensive |

### 8. What are components in React?

Components are independent and reusable pieces of UI.

For example, a website can have:

- Header component
- Navbar component
- Sidebar component
- Footer component

Example:

jsx

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}

export default Welcome;
```

### 9. What is the difference between functional and class components?

| Functional Components | Class Components |
| --- | --- |
| JavaScript functions | JavaScript classes |
| Use Hooks | Use lifecycle methods |
| No `this` keyword required | Use `this` keyword |
| Less code | Usually more code |
| Recommended for modern React | Mainly found in older React codebases |

Example:

Functional component:

jsx

```jsx
function App() {
  return <h1>Hello</h1>;
}
```

Class component:

jsx

```jsx
class App extends React.Component {
  render() {
    return <h1>Hello</h1>;
  }
}
```

### 10. What are props in React?

Props stand for properties.

Props are used to pass data from a parent component to a child component.

Example:

jsx

```jsx
function Welcome(props) {
  return <h1>Hello {props.name}</h1>;
}

function App() {
  return <Welcome name="Rahul" />;
}
```

Output:

text

```text
Hello Rahul
```

Props are read-only from the receiving component's perspective.

### 11. What is state in React?

State is an object or value that stores data inside a component.

When state changes, React can re-render the component.

Example:

jsx

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </>
  );
}
```

### 12. What is the difference between props and state?

| Props | State |
| --- | --- |
| Passed from parent | Managed inside a component |
| Read-only | Updated using state setters |
| Used to pass data | Used to manage changing data |
| Controlled by parent | Controlled by the component that owns it |

### 13. What is one-way data binding?

One-way data binding means data flows in one direction, from parent components to child components through props.

Example:

jsx

```jsx
function Child({ name }) {
  return <h1>{name}</h1>;
}

function Parent() {
  return <Child name="React" />;
}
```

If the child needs to communicate with the parent, the parent can pass a callback function as a prop.

### 14. What is conditional rendering?

Conditional rendering means displaying UI based on a condition.

Example:

jsx

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? <h1>Welcome</h1> : <h1>Please Login</h1>}
    </div>
  );
}
```

We can use:

- if/else
- Ternary operator
- Logical AND (`&&`)

### 15. What is list rendering?

List rendering means displaying multiple elements using JavaScript methods such as `map()`.

Example:

jsx

```jsx
function App() {
  const users = ["Rahul", "Amit", "Priya"];

  return (
    <ul>
      {users.map((user) => (
        <li key={user}>{user}</li>
      ))}
    </ul>
  );
}
```

### 16. Why do we use keys in React?

Keys help React identify which items have changed, been added, or removed in a list.

Example:

jsx

```jsx
{users.map((user) => (
  <li key={user.id}>{user.name}</li>
))}
```

We should use unique and stable keys whenever possible.

Avoid using array indexes as keys when list items can be reordered, inserted, or deleted.

### 17. What is React Fragment?

React Fragment allows us to group multiple elements without creating an extra DOM element.

Example:

jsx

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome to React</p>
    </>
  );
}
```

### 18. What is the purpose of useState?

`useState` is a React Hook used to manage state in functional components.

Example:

jsx

```jsx
const [name, setName] = useState("Rahul");

setName("Amit");
```

Here:

- `name` stores the current state.
- `setName` updates the state.
- `"Rahul"` is the initial value.

### 19. What is the purpose of useEffect?

`useEffect` is used to synchronize a component with external systems, such as:

- API calls
- Event listeners
- Timers
- Subscriptions

Example:

jsx

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component mounted");
  }, []);

  return <h1>Hello React</h1>;
}
```

### 20. What is the difference between onClick and onclick?

| onClick | onclick |
| --- | --- |
| Used in React JSX | Used in standard HTML |
| Written in camelCase | Written in lowercase |
| Accepts a function | Accepts an event handler |
| Example: `onClick={handleClick}` | Example: `onclick="handleClick()"` |

React example:

jsx

```jsx
<button onClick={handleClick}>
  Click Me
</button>
```

# 2. React Hooks Interview Questions

### 21. What are React Hooks?

Hooks are special React functions that allow functional components to use React features such as state, context, refs, and effects.

Examples:

- useState
- useEffect
- useRef
- useMemo
- useCallback
- useContext

### 22. Why were Hooks introduced?

Hooks were introduced in React 16.8.

They were introduced to:

- Manage state in functional components.
- Reuse stateful logic.
- Reduce complex class component code.
- Avoid confusion around the `this` keyword.
- Organize related logic together.

### 23. Explain useState with an example.

`useState` manages component state.

Example:

jsx

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>

      <button onClick={() => setCount(prev => prev + 1)}>
        Increase
      </button>
    </div>
  );
}
```

Whenever we click the button, the count increases by one.

### 24. Explain useEffect with an example.

`useEffect` handles side effects in React.

Example:

jsx

```jsx
import { useEffect, useState } from "react";

function App() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => setUsers(data));
  }, []);

  return (
    <div>
      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

Here, the API call runs after the component commits its initial render.

### 25. What is the difference between useEffect and useLayoutEffect?

| useEffect | useLayoutEffect |
| --- | --- |
| Runs after the DOM commit | Runs after DOM mutations but before browser repaint |
| Generally does not block painting | Can block browser painting |
| Used for API calls and subscriptions | Used for DOM measurements and layout adjustments |
| Preferred in most cases | Used when layout must be measured before paint |

### 26. What is useRef?

`useRef` is a Hook used to store a mutable value that persists between renders without triggering a re-render when changed.

It is also used to access DOM elements.

Example:

jsx

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusInput}>Focus</button>
    </>
  );
}
```

### 27. What is the difference between useRef and useState?

| useRef | useState |
| --- | --- |
| Stores mutable values | Stores component state |
| Changing it does not trigger a render | Updating it schedules a render |
| Can access DOM elements | Cannot directly access DOM elements |
| Has `.current` property | Returns state and setter |

### 28. What is useMemo?

`useMemo` is used to memoize the result of an expensive calculation.

It avoids recalculating a value unless its dependencies change.

Example:

jsx

```jsx
import { useMemo } from "react";

function App({ numbers }) {
  const total = useMemo(() => {
    console.log("Calculating...");
    return numbers.reduce((a, b) => a + b, 0);
  }, [numbers]);

  return <h1>Total: {total}</h1>;
}
```

### 29. What is useCallback?

`useCallback` memoizes a function reference between renders until its dependencies change.

Example:

jsx

```jsx
import { useCallback, useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Button clicked");
  }, []);

  return (
    <button onClick={handleClick}>
      Click {count}
    </button>
  );
}
```

### 30. What is React.memo?

`React.memo` is a higher-order component that can prevent unnecessary re-renders when a component receives unchanged props.

Example:

jsx

```jsx
import React from "react";

const Child = React.memo(function Child({ name }) {
  console.log("Child rendered");

  return <h1>{name}</h1>;
});
```

By default, React.memo compares props shallowly.

### 31. What is useContext?

`useContext` is used to access data from React Context without passing props through every intermediate component.

Example:

jsx

```jsx
import { createContext, useContext } from "react";

const UserContext = createContext();

function Child() {
  const user = useContext(UserContext);

  return <h1>Hello {user}</h1>;
}

function App() {
  return (
    <UserContext.Provider value="Rahul">
      <Child />
    </UserContext.Provider>
  );
}
```

### 32. What is a custom Hook?

A custom Hook is a JavaScript function whose name starts with `use` and which can use other React Hooks.

It helps reuse stateful logic across components.

Example:

jsx

```jsx
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}

function App() {
  const { count, increment } = useCounter();

  return (
    <>
      <h1>{count}</h1>
      <button onClick={increment}>Increase</button>
    </>
  );
}
```

### 33. Can we call Hooks inside conditions or loops?

No. We should call Hooks:

- At the top level of functional components.
- At the top level of custom Hooks.

We should not call Hooks inside:

- Conditions
- Loops
- Nested functions
- Regular JavaScript functions

This ensures Hooks are called in the same order on every render.

### 34. What happens when the dependency array of useEffect is empty?

When we provide an empty dependency array:

jsx

```jsx
useEffect(() => {
  console.log("Executed");
}, []);
```

The Effect runs after the initial commit and does not re-run because of ordinary component updates.

In React Strict Mode, development may run an additional setup and cleanup cycle.

### 35. What happens if we don't provide a dependency array?

Example:

jsx

```jsx
useEffect(() => {
  console.log("Executed");
});
```

The Effect runs after every committed render.

### 36. How do you prevent unnecessary API calls in useEffect?

We can:

- Use the correct dependency array.
- Avoid unnecessary state updates.
- Use debouncing for search input.
- Cancel outdated requests using AbortController.
- Avoid duplicate requests caused by incorrect Effect logic.
- Use libraries such as React Query or SWR for caching and request management.

Example:

jsx

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch("/api/users", {
    signal: controller.signal
  })
    .then(res => res.json())
    .then(data => setUsers(data))
    .catch(error => {
      if (error.name !== "AbortError") {
        console.error(error);
      }
    });

  return () => controller.abort();
}, []);
```

### 37. What is the cleanup function in useEffect?

A cleanup function is used to remove or cancel resources created by an Effect.

It is useful for:

- Clearing timers.
- Removing event listeners.
- Cancelling requests.
- Unsubscribing from subscriptions.

Example:

jsx

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Running...");
  }, 1000);

  return () => {
    clearInterval(timer);
  };
}, []);
```

# 3. Advanced React Interview Questions

### 38. What is prop drilling?

Prop drilling means passing props through multiple intermediate components to reach a deeply nested child component.

Example:

jsx

```jsx
function App() {
  return <Parent user="Rahul" />;
}

function Parent({ user }) {
  return <Child user={user} />;
}

function Child({ user }) {
  return <h1>{user}</h1>;
}
```

Here, the Parent passes the data even though it may not need it.

### 39. How can you avoid prop drilling?

We can avoid prop drilling using:

- Context API
- Redux
- Zustand
- Component composition

### 40. What is Context API?

Context API is a built-in React feature used to share data between components without manually passing props through every level.

Common use cases:

- Authentication information
- Theme management
- Language preferences
- User information

It consists of:

- `createContext()`
- Context Provider
- `useContext()`

### 41. What is Redux, and why do we use it?

Redux is a predictable state management library used to manage shared application state.

We use Redux when an application has complex state shared across multiple components.

Main concepts:

- Store: Holds application state.
- Actions: Describe what happened.
- Reducers: Calculate the next state.
- Dispatch: Sends actions to the store.
- Selectors: Read data from the store.

### 42. What is the difference between Redux and Context API?

| Redux | Context API |
| --- | --- |
| External state management library | Built into React |
| Provides centralized state management | Shares values through a component tree |
| Supports middleware | Does not provide middleware by itself |
| Provides selectors and structured update patterns | Uses context consumers |
| Useful for complex shared state | Useful for simpler shared data |

### 43. What is Redux Toolkit?

Redux Toolkit (RTK) is the official recommended way to write Redux logic.

It reduces boilerplate code and makes Redux easier to use.

Features:

- `configureStore()`
- `createSlice()`
- `createAsyncThunk()`
- Built-in Immer support
- Redux DevTools integration

Example:

jsx

```jsx
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { count: 0 },

  reducers: {
    increment: (state) => {
      state.count += 1;
    }
  }
});

export const { increment } = counterSlice.actions;

export default counterSlice.reducer;
```

### 44. What is middleware in Redux?

Middleware is a function that runs between dispatching an action and the reducer processing it.

It is used for:

- API calls
- Logging
- Asynchronous operations
- Error handling

Examples:

- Redux Thunk
- Redux Saga
- Redux Logger

### 45. What is lazy loading?

Lazy loading means loading a component only when it is needed instead of loading everything initially.

Example:

jsx

```jsx
import { lazy, Suspense } from "react";

const About = lazy(() => import("./About"));

function App() {
  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <About />
    </Suspense>
  );
}
```

Benefits:

- Reduces initial JavaScript loading.
- Improves initial loading performance.
- Helps optimize large applications.

### 46. What is code splitting?

Code splitting means dividing a large JavaScript bundle into smaller chunks.

These chunks can be loaded when required.

Common methods:

- React.lazy()
- Dynamic import()
- Route-based splitting

Difference: Code splitting is the technique, while lazy loading is the strategy of loading a resource only when needed.

### 47. What is React Suspense?

Suspense allows React to display fallback UI while a supported child component or resource is loading.

Example:

jsx

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

### 48. What are Higher-Order Components (HOC)?

A Higher-Order Component is a function that takes a component and returns an enhanced component.

Example:

jsx

```jsx
function withMessage(Component) {
  return function EnhancedComponent() {
    return (
      <Component message="Hello React" />
    );
  };
}

function Welcome({ message }) {
  return <h1>{message}</h1>;
}

const EnhancedWelcome = withMessage(Welcome);
```

HOCs are used for reusing component logic.

### 49. What are controlled and uncontrolled components?

| Controlled Components | Uncontrolled Components |
| --- | --- |
| Form data is managed by React state | Form data is managed by the DOM |
| Use value and onChange | Often use refs |
| More control over form values | Less code in simple forms |
| Easier validation | Useful for simple DOM-managed inputs |

Controlled example:

jsx

```jsx
function App() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={e => setName(e.target.value)}
    />
  );
}
```

Uncontrolled example:

jsx

```jsx
function App() {
  const inputRef = useRef(null);

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => alert(inputRef.current.value)}>
        Submit
      </button>
    </>
  );
}
```

### 50. What is reconciliation in React?

Reconciliation is the process React uses to compare the previous and new UI descriptions and determine what changes are needed.

React uses this process to update the UI efficiently.

Keys help React identify elements in lists during reconciliation.

### 51. What is React Fiber?

React Fiber is the internal reconciliation architecture introduced in React 16.

It allows React to:

- Break rendering work into smaller units.
- Prioritize updates.
- Pause and resume rendering work.
- Support concurrent rendering features.

### 52. What is an error boundary?

An Error Boundary is a React component that catches JavaScript errors in its child component tree during rendering and displays fallback UI.

Example:

jsx

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong!</h2>;
    }

    return this.props.children;
  }
}
```

Important: Traditional Error Boundaries do not catch errors in event handlers, asynchronous callbacks, or server-side rendering.

### 53. What is Server-Side Rendering (SSR)?

SSR means rendering React components into HTML on the server and sending that HTML to the browser.

Benefits:

- Faster initial content display in many situations.
- Better search engine discoverability.
- Useful for content-heavy websites.

Frameworks such as Next.js support SSR.

### 54. What is hydration?

Hydration is the process where React attaches its event handling and client-side behavior to HTML that was already rendered on the server.

For example:

1. Server generates HTML.
2. Browser displays the HTML.
3. React loads in the browser.
4. React hydrates the HTML to make it interactive.

### 55. What is the difference between CSR and SSR?

| CSR | SSR |
| --- | --- |
| Client-Side Rendering | Server-Side Rendering |
| Rendering mainly happens in the browser | Initial HTML is generated on the server |
| Browser receives HTML and JavaScript | Browser receives pre-rendered HTML |
| Initial content may take longer to appear | Initial content can appear sooner |
| SEO requires additional consideration | Often easier for search engines to discover content |

### 56. What is batching in React?

Batching means grouping multiple state updates together to reduce unnecessary rendering.

Example:

jsx

```jsx
function App() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  function handleClick() {
    setCount(prev => prev + 1);
    setName("Rahul");
  }

  return (
    <button onClick={handleClick}>
      Update
    </button>
  );
}
```

React can batch these updates into one render.

React 18 introduced automatic batching for more update scenarios.

### 57. What is concurrent rendering?

Concurrent rendering is a React capability that allows rendering work to be interruptible and prioritized.

It helps React keep the UI responsive during complex updates.

Important features include:

- `useTransition`
- `useDeferredValue`
- Suspense
- Concurrent rendering architecture

It does not mean React renders multiple components simultaneously on separate CPU threads.

# 4. Important React Topics to Prepare for Practical Interviews

Apart from the questions above, interviewers often ask candidates to write small React programs.

Here are 10 important coding questions:

| No. | Coding question | Important concept |
| --- | --- | --- |
| 1 | Create a counter application | useState |
| 2 | Create a show/hide password feature | Conditional rendering |
| 3 | Create a Todo application | State and list rendering |
| 4 | Fetch data from an API | useEffect and fetch |
| 5 | Create a search filter | filter() and useState |
| 6 | Create a login form | Controlled components |
| 7 | Pass data from child to parent | Callback props |
| 8 | Create a dark/light theme | Context API |
| 9 | Create pagination | State and array methods |
| 10 | Implement React Router | Routing |

# 5. Most Important Questions for Quick Revision

If you have limited time before an interview, prioritize these topics:

1. What is React?
2. What is JSX?
3. What is Virtual DOM?
4. Props vs State.
5. Functional vs Class Components.
6. useState and useEffect.
7. useRef vs useState.
8. useMemo vs useCallback.
9. React.memo.
10. What is Context API?
11. What is Redux Toolkit?
12. What is prop drilling?
13. Controlled vs Uncontrolled Components.
14. What is React Fiber?
15. What is reconciliation?
16. What is lazy loading?
17. What is code splitting?
18. What is SSR and CSR?
19. What is hydration?
20. What is concurrent rendering?

## 6. Test Your React Interview Preparation

Try answering these questions without looking at the answers.

React MCQ Practice

0/5 answered

1. Which Hook is used to manage state in functional components?

useEffect

useState

useRef

useMemo

2. Which React feature helps identify list items?

Props

Fragments

Keys

Refs

3. Which Hook is used to access a DOM element?

useRef

useMemo

useContext

useCallback

4. What is used to share data without prop drilling?

useState only

Context API

React.memo

Fragment

5. What does useMemo return?

A memoized value

A DOM element

A new component

A Promise

 Submit Answers

Interview tip: Don't just memorize definitions. For every React concept, prepare three things: what it is, why we use it, and one practical code example. This will help you answer both theoretical and practical interview questions confidently.
