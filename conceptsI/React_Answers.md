# React Interview Questions with Answers – Complete Preparation Guide

Below are important React interview questions with answers, including scenario-based questions, practical coding examples, Hooks, Redux, JavaScript, API integration, and real-world project situations.

# 1. React basic interview questions and answers

### 1. What is React?

React is an open-source JavaScript library used to build user interfaces, especially single-page applications (SPAs).

Main features:

- Component-based architecture.
- Virtual DOM.
- Reusable components.
- One-way data flow.
- Hooks for managing state and side effects.

### 2. What is JSX?

JSX stands for JavaScript XML. It allows us to write HTML-like syntax inside JavaScript.

jsx

```jsx
function App() {
  const name = "React";

  return <h1>Hello {name}</h1>;
}
```

JSX is converted into JavaScript using tools such as Babel.

### 3. What is Virtual DOM?

Virtual DOM is a lightweight representation of the actual DOM.

When state changes:

1. React renders an updated virtual tree.
2. React compares it with the previous tree.
3. React identifies the required changes.
4. React updates the actual DOM accordingly.

This process is part of reconciliation.

### 4. What is the difference between props and state?

| Props | State |
| --- | --- |
| Passed from parent to child | Managed inside a component |
| Read-only for the receiving component | Updated using state setters |
| Used to pass data | Used to manage changing data |
| Controlled by parent | Controlled by component or state owner |

Example:

jsx

```jsx
function Child({ name }) {
  return <h1>{name}</h1>;
}

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <Child name="John" />
      <button onClick={() => setCount(count + 1)}>
        {count}
      </button>
    </>
  );
}
```

### 5. What are components in React?

Components are reusable building blocks of a React application.

There are two traditional types:

- Functional components.
- Class components.

Modern React development primarily uses functional components and Hooks.

### 6. What is the difference between functional and class components?

| Functional component | Class component |
| --- | --- |
| JavaScript function | ES6 class |
| Uses Hooks | Uses lifecycle methods |
| Simpler syntax | More boilerplate |
| No `this` keyword required | Uses `this` for instance properties |

### 7. What is one-way data binding?

In React, data generally flows from parent components to child components through props.

If a child needs to update parent state, the parent can pass a callback function to the child.

### 8. Why do we use keys in React?

Keys help React identify which list items have changed, been added, or removed.

jsx

```jsx
const users = ["John", "David", "Alex"];

function App() {
  return (
    <ul>
      {users.map((user, index) => (
        <li key={user}>{user}</li>
      ))}
    </ul>
  );
}
```

Prefer unique, stable IDs instead of array indexes when possible.

### 9. What is React Fragment?

Fragments allow us to group multiple elements without creating an additional DOM element.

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

### 10. What is conditional rendering?

Conditional rendering means displaying UI based on a condition.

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

# 2. React Hooks interview questions and answers

### 11. What are React Hooks?

Hooks are functions that allow functional components to use React features such as state, context, refs, and effects.

Common Hooks:

- `useState`
- `useEffect`
- `useContext`
- `useRef`
- `useMemo`
- `useCallback`
- `useReducer`

### 12. What is useState?

`useState` is used to manage component state.

jsx

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{count}</h2>
      <button onClick={() => setCount(prev => prev + 1)}>
        Increment
      </button>
    </>
  );
}
```

### 13. What is useEffect?

`useEffect` is used to synchronize a component with external systems, such as APIs, subscriptions, and timers.

jsx

```jsx
import { useEffect } from "react";

useEffect(() => {
  console.log("Component mounted");

  return () => {
    console.log("Cleanup executed");
  };
}, []);
```

### 14. Explain the dependency array of useEffect.

There are three cases:

Without dependency array:

jsx

```jsx
useEffect(() => {
  console.log("Runs after every committed render");
});
```

Empty dependency array:

jsx

```jsx
useEffect(() => {
  console.log("Runs after initial mount");
}, []);
```

With dependencies:

jsx

```jsx
useEffect(() => {
  console.log("Runs when count changes");
}, [count]);
```

Note: In React Strict Mode, development can run an additional setup and cleanup cycle to help identify bugs.

### 15. What is useRef?

`useRef` stores a mutable value that persists between renders without triggering a re-render when changed.

Example: Focus an input field.

jsx

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>
        Focus
      </button>
    </>
  );
}
```

### 16. Difference between useRef and useState?

| useRef | useState |
| --- | --- |
| Does not trigger re-render | Triggers re-render when updated |
| Mutable `.current` property | Updated using setter |
| Used for DOM references and persistent values | Used for UI state |

### 17. What is useMemo?

`useMemo` caches the result of a calculation between renders until its dependencies change.

jsx

```jsx
const total = useMemo(() => {
  return products.reduce((sum, item) => sum + item.price, 0);
}, [products]);
```

Useful for expensive calculations.

### 18. What is useCallback?

`useCallback` caches a function reference between renders until its dependencies change.

jsx

```jsx
const handleClick = useCallback(() => {
  console.log("Button clicked");
}, []);
```

It is useful when passing callbacks to memoized child components.

### 19. Difference between useMemo and useCallback?

| useMemo | useCallback |
| --- | --- |
| Caches calculated value | Caches function reference |
| Returns a value | Returns a function |
| Used for expensive calculations | Used for callback optimization |

### 20. What is useContext?

`useContext` allows components to access shared data without passing props through every intermediate component.

jsx

```jsx
import { createContext, useContext } from "react";

const UserContext = createContext();

function Profile() {
  const user = useContext(UserContext);

  return <h1>{user}</h1>;
}

function App() {
  return (
    <UserContext.Provider value="John">
      <Profile />
    </UserContext.Provider>
  );
}
```

### 21. What is a custom Hook?

A custom Hook is a reusable JavaScript function that uses React Hooks.

Example:

jsx

```jsx
import { useState } from "react";

function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => setCount(c => c + 1);

  return { count, increment };
}
```

Usage:

jsx

```jsx
function App() {
  const { count, increment } = useCounter();

  return <button onClick={increment}>{count}</button>;
}
```

# 3. Advanced React interview questions and answers

### 22. What is prop drilling?

Prop drilling means passing data through multiple components just to reach a deeply nested component.

Solution:

- Context API.
- Redux.
- Component composition.

### 23. What is Redux?

Redux is a state management library used to manage shared application state in a predictable way.

Main concepts:

- Store: Holds application state.
- Action: Describes what happened.
- Reducer: Determines how state changes.
- Dispatch: Sends an action to the store.

### 24. What is Redux Toolkit?

Redux Toolkit (RTK) is the recommended approach for writing Redux logic.

It reduces boilerplate and provides utilities such as:

- `configureStore`
- `createSlice`
- `createAsyncThunk`

Example:

jsx

```jsx
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { count: 0 },
  reducers: {
    increment: state => {
      state.count += 1;
    },
    decrement: state => {
      state.count -= 1;
    }
  }
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

### 25. Difference between Redux and Context API?

| Context API | Redux Toolkit |
| --- | --- |
| Built into React | External library |
| Useful for shared values | Useful for complex shared state |
| Less setup | More structured setup |
| No built-in async middleware | Supports middleware and async workflows |
| No built-in Redux DevTools | Redux DevTools support |

### 26. What is lazy loading?

Lazy loading means loading components only when required.

jsx

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <Dashboard />
    </Suspense>
  );
}
```

### 27. What is React.memo?

`React.memo` is a higher-order component that can skip rendering a component when its props are unchanged.

jsx

```jsx
const Child = React.memo(function Child({ name }) {
  return <h1>{name}</h1>;
});
```

### 28. What is a controlled component?

A controlled component is a form element whose value is controlled by React state.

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

### 29. What is an uncontrolled component?

An uncontrolled component manages its own input value through the DOM, often accessed using a ref.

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

### 30. What is an Error Boundary?

An Error Boundary is a React component that catches rendering errors in its child component tree and displays fallback UI.

Traditionally, Error Boundaries are implemented using class components.

They do not catch errors in event handlers or ordinary asynchronous callbacks.

# 4. Scenario-based React interview questions with answers

These questions are very important for real-world interviews.

## Scenario 1: API is calling multiple times. How will you solve it?

Answer:

First, I will check the `useEffect` dependency array. Then I will check whether state updates are triggering additional renders and whether Strict Mode is enabled.

I will also check whether the component is mounting and unmounting repeatedly.

Example:

jsx

```jsx
useEffect(() => {
  fetchUsers();
}, []);
```

For a real API request, I would also handle loading, errors, and request cancellation.

## Scenario 2: How will you prevent unnecessary re-rendering?

Answer:

I will use:

- `React.memo` for memoizing components.
- `useMemo` for expensive calculations.
- `useCallback` for function references.
- Proper state management.
- Component splitting to isolate updates.

I will first identify the actual performance bottleneck using React DevTools Profiler.

## Scenario 3: How do you implement search functionality?

Answer:

I will use a controlled input and implement debouncing so that the API is not called on every keystroke.

jsx

```jsx
import { useEffect, useState } from "react";

function Search() {
  const [search, setSearch] = useState("");
  const [users, setUsers] = useState([]);

  useEffect(() => {
    if (!search.trim()) {
      setUsers([]);
      return;
    }

    const timer = setTimeout(async () => {
      const response = await fetch(
        `/api/users?search=${encodeURIComponent(search)}`
      );

      const data = await response.json();
      setUsers(data);
    }, 500);

    return () => clearTimeout(timer);
  }, [search]);

  return (
    <>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search users"
      />

      {users.map(user => (
        <p key={user.id}>{user.name}</p>
      ))}
    </>
  );
}
```

## Scenario 4: How do you pass data from child to parent?

Answer:

I will pass a callback function from the parent component to the child component.

jsx

```jsx
function Parent() {
  const [message, setMessage] = useState("");

  return (
    <>
      <h2>{message}</h2>
      <Child sendData={setMessage} />
    </>
  );
}

function Child({ sendData }) {
  return (
    <button onClick={() => sendData("Hello Parent")}>
      Send Data
    </button>
  );
}
```

## Scenario 5: How will you implement protected routes?

Answer:

I will maintain authentication state and create a protected route component. If the user is authenticated, I will allow access; otherwise, I will redirect to the login page.

Example using React Router:

jsx

```jsx
import { Navigate, Outlet } from "react-router-dom";

function ProtectedRoute() {
  const isAuthenticated = Boolean(
    localStorage.getItem("token")
  );

  return isAuthenticated
    ? <Outlet />
    : <Navigate to="/login" replace />;
}
```

For production applications, authentication must also be validated by the backend. A client-side route guard alone is not security.

## Scenario 6: How do you handle API errors?

Answer:

I will use try-catch and maintain loading and error states.

jsx

```jsx
function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const fetchUsers = async () => {
    try {
      setLoading(true);
      setError("");

      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Failed to fetch users");
      }

      const data = await response.json();
      setUsers(data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <>
      <button onClick={fetchUsers}>Load Users</button>
      {loading && <p>Loading...</p>}
      {error && <p>{error}</p>}
      {users.map(user => <p key={user.id}>{user.name}</p>)}
    </>
  );
}
```

## Scenario 7: How do you handle 10,000 records?

Answer:

Rendering 10,000 elements at once can impact performance.

I will use:

- Server-side pagination.
- Infinite scrolling if appropriate.
- Virtualization using libraries such as `react-window`.
- Search and filtering.
- Efficient API responses.

## Scenario 8: How do you implement form validation?

Answer:

I will validate the required fields, email format, password length, and confirm-password matching.

For complex forms, I can use React Hook Form with Zod or Yup.

## Scenario 9: How do you share login user information across components?

Answer:

If multiple components need login user information, I can use Context API or Redux Toolkit.

For example, the Navbar, Dashboard, and Profile components can access the same user information without passing props through multiple levels.

## Scenario 10: What will you do if an API response comes in the wrong order?

Answer:

I will use `AbortController` to cancel the previous API request or use a request identifier to ignore stale responses.

This ensures older API responses do not overwrite the latest search results.

# 5. JavaScript interview questions with answers

| Question | Answer |
| --- | --- |
| What is hoisting? | JavaScript processes declarations before executing code. |
| What is closure? | A function retains access to variables from its outer lexical scope. |
| What is a Promise? | An object representing eventual completion or failure of an asynchronous operation. |
| What is async/await? | Syntax for writing Promise-based asynchronous code. |
| What is event bubbling? | An event propagates from the target element toward its ancestors. |
| What is event delegation? | Handling child events through a common parent listener. |
| What is destructuring? | Extracting values from arrays or properties from objects. |
| What is spread operator? | Expands iterable or object properties. |
| What is debounce? | Executes a function after a period of inactivity. |
| What is throttle? | Limits how frequently a function executes. |
| Difference between `let` and `var`? | `let` is block-scoped; `var` is function-scoped. |
| Difference between `==` and `===`? | `==` allows type coercion; `===` checks type and value. |

### Example: Difference between map, filter, and reduce

javascript

```javascript
const numbers = [1, 2, 3, 4, 5];

// map: Transform elements
const doubled = numbers.map(n => n * 2);

// filter: Select elements
const even = numbers.filter(n => n % 2 === 0);

// reduce: Calculate a single result
const total = numbers.reduce((sum, n) => sum + n, 0);

console.log(doubled);
console.log(even);
console.log(total);
```

# 6. Practical coding interview questions with answers

### 1. Reverse a string

javascript

```javascript
const str = "React";

const result = str.split("").reverse().join("");

console.log(result); // tcaeR
```

### 2. Remove duplicate elements from an array

javascript

```javascript
const arr = [1, 2, 3, 2, 4, 1];

const result = [...new Set(arr)];

console.log(result); // [1, 2, 3, 4]
```

### 3. Find the largest number

javascript

```javascript
const arr = [10, 50, 20, 80, 30];

const largest = Math.max(...arr);

console.log(largest); // 80
```

### 4. Check whether a string is palindrome

javascript

```javascript
function isPalindrome(str) {
  const value = str.toLowerCase();

  return value === value.split("").reverse().join("");
}

console.log(isPalindrome("madam")); // true
```

### 5. Create a counter

jsx

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{count}</h2>

      <button onClick={() => setCount(c => c + 1)}>
        +
      </button>

      <button onClick={() => setCount(c => c - 1)}>
        -
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </>
  );
}
```

# 7. Real-world project interview questions

These are questions interviewers ask to understand your actual development experience.

| Interview question | What your answer should cover |
| --- | --- |
| Explain your current project. | Project purpose, architecture, modules and technologies |
| What was your role? | Responsibilities and contributions |
| How do you integrate APIs? | Axios/fetch, loading, errors and response handling |
| How do you manage state? | useState, Context API or Redux |
| How do you handle authentication? | Login, token management and protected routes |
| How do you improve performance? | Memoization, lazy loading and pagination |
| How do you manage forms? | Controlled inputs and validation |
| How do you handle bugs? | Debugging, logs and React DevTools |
| How do you reuse components? | Reusable UI components and custom Hooks |
| How do you deploy React applications? | Build process, environment variables and hosting |

## 8. Most important scenario questions to prepare

Try to answer these without looking at the solutions.

1. An API is returning 401 Unauthorized. How will you debug it?
2. Your page is showing duplicate API requests. How will you fix it?
3. A child component is rendering 20 times unnecessarily. What will you do?
4. You need to update a specific item in an array stored in state. How?
5. How will you implement a shopping cart?
6. How will you implement pagination with an API?
7. How will you implement infinite scrolling?
8. How will you prevent duplicate form submissions?
9. How will you implement file upload with a progress indicator?
10. How will you implement role-based access control?
11. How will you handle an expired authentication token?
12. How will you implement dependent dropdowns?
13. How will you handle multiple API calls on one page?
14. How will you implement a reusable modal?
15. How will you optimize a slow React application?

# 9. Interview preparation priority

## React preparation checklist

Your preparation progress

# 0%

0 of 12 topics completed

[ ]React fundamentals and JSX

[ ]Props, state and component lifecycle

[ ]useState and useEffect

[ ]useRef, useMemo and useCallback

[ ]Context API and Redux Toolkit

[ ]API integration and error handling

[ ]React Router and protected routes

[ ]Debouncing and throttling

[ ]Performance optimization

[ ]JavaScript ES6+

[ ]Array and string coding problems

[ ]Real-world scenario-based questions

## 10. Let's start a real React interview

I recommend practicing one question at a time. I'll ask a question, you answer, and I'll evaluate your response like a technical interviewer.

Mock interview – Question 1

Easy

What is the difference between `useEffect` and `useLayoutEffect` in React?

Explain:

- When does each Hook execute?
- What is the difference in browser rendering?
- Give one real-world use case for each.

 Submit Answer

I'll evaluate your answer based on technical correctness, explanation, practical knowledge, and interview readiness.

---
Complete React Interview Questions & Answers – 150+ Questions
This is a comprehensive React interview preparation guide with answers, explanations, code examples, and real-world scenarios. It covers fresher to 5+ years of experience.

1. React fundamentals
Q1. What is React?
React is an open-source JavaScript library developed by Meta for building user interfaces.

Its main features are:

Component-based architecture.

Virtual DOM.

Reusable components.

One-way data flow.

Hooks for state and side-effect management.

Q2. What are the advantages of React?
Reusable components.

Fast UI updates through reconciliation.

Easy state management.

Large ecosystem.

Declarative UI development.

Strong community support.

Q3. What is JSX?
JSX stands for JavaScript XML. It allows us to write HTML-like syntax inside JavaScript.

jsx
function App() {
  const name = "John";

  return <h1>Hello {name}</h1>;
}
JSX is transformed into JavaScript calls by a compiler.

Q4. What is Virtual DOM?
Virtual DOM is a lightweight JavaScript representation of the UI.

When state changes:

React renders a new UI representation.

React compares the new representation with the previous one.

React determines the necessary updates.

React commits the changes to the real DOM.

Q5. What is the difference between Virtual DOM and Real DOM?
Virtual DOM

Real DOM

JavaScript representation

Actual browser document structure

Managed by React

Managed by browser

Used for reconciliation

Displays the actual UI

Updates are calculated first

Actual DOM changes are committed

Q6. What are components in React?
Components are reusable building blocks of a React application.

Example:

jsx
function Header() {
  return <h1>Welcome</h1>;
}

function App() {
  return (
    <>
      <Header />
      <p>Hello React</p>
    </>
  );
}
Q7. What are the types of components?
Traditionally:

Functional components.

Class components.

Modern React applications primarily use functional components.

Q8. What are props?
Props are read-only inputs passed from a parent component to a child component.

jsx
function User({ name }) {
  return <h1>{name}</h1>;
}

function App() {
  return <User name="John" />;
}
Q9. What is state?
State is data managed by a component that can change over time and trigger re-rendering.

jsx
const [count, setCount] = useState(0);
Q10. Difference between props and state?
Props

State

Passed by parent

Managed by component or state owner

Read-only for child

Updated using setter

Used for communication

Used for dynamic data

Changes when parent supplies new values

Changes through state updates

Q11. What is one-way data binding?
React follows one-way data flow, meaning data generally moves from parent to child through props.

Child components can communicate changes to parents through callback functions.

Q12. What is React Fragment?
Fragments allow grouping multiple elements without adding an extra DOM node.

jsx
<>
  <h1>Hello</h1>
  <p>Welcome</p>
</>
Q13. Why do we use keys?
Keys help React identify list items during reconciliation.

jsx
const users = [
  { id: 1, name: "John" },
  { id: 2, name: "Alex" }
];

users.map(user => (
  <h2 key={user.id}>{user.name}</h2>
));
Use stable unique IDs instead of array indexes whenever possible.

Q14. What is conditional rendering?
Displaying UI based on a condition.

jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? <h1>Welcome</h1> : <h1>Login</h1>}
    </div>
  );
}
Q15. What is list rendering?
List rendering means displaying multiple elements using JavaScript methods such as map().

jsx
const users = ["John", "Alex", "David"];

function App() {
  return (
    <>
      {users.map(user => <p key={user}>{user}</p>)}
    </>
  );
}
2. React Hooks – Important interview questions
Q16. What are Hooks?
Hooks are functions that let functional components use React features such as state, context, refs and effects.

Examples:

useState

useEffect

useContext

useRef

useMemo

useCallback

useReducer

Q17. What is useState?
useState manages component state.

jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{count}</h2>
      <button onClick={() => setCount(c => c + 1)}>
        Increment
      </button>
    </>
  );
}
Q18. What is useEffect?
useEffect synchronizes a component with external systems such as APIs, subscriptions and timers.

jsx
useEffect(() => {
  console.log("Effect executed");

  return () => {
    console.log("Cleanup executed");
  };
}, []);
Q19. Explain the dependency array of useEffect.
Without dependency array: Runs after every committed render.

jsx
useEffect(() => {
  console.log("Runs after every render");
});
Empty dependency array: Runs after initial mount, with an additional development setup/cleanup cycle under Strict Mode.

jsx
useEffect(() => {
  console.log("Mounted");
}, []);
With dependency array: Runs when a dependency changes.

jsx
useEffect(() => {
  console.log(count);
}, [count]);
Q20. What is the difference between useEffect and useLayoutEffect?
useEffect

useLayoutEffect

Runs after the DOM commit

Runs after DOM mutations

Usually allows browser paint first

Runs before browser paint

Used for API calls and subscriptions

Used for layout measurements

Does not block paint in the usual case

Can block browser painting

Example use case: useLayoutEffect can measure an element's dimensions before the user sees the updated layout.

Q21. What is useRef?
useRef stores a mutable value between renders without triggering a re-render when the value changes.

Example:

jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  return (
    <>
      <input ref={inputRef} />

      <button onClick={() => inputRef.current.focus()}>
        Focus Input
      </button>
    </>
  );
}
Q22. Difference between useRef and useState?
useRef

useState

Mutable reference

Reactive state

Updating does not cause re-render

Updating causes re-render

Used for DOM references

Used for UI updates

Access through .current

Access through state variable

Q23. What is useMemo?
useMemo caches the result of a calculation until its dependencies change.

jsx
const total = useMemo(() => {
  return products.reduce(
    (sum, item) => sum + item.price,
    0
  );
}, [products]);
Q24. What is useCallback?
useCallback caches a function reference until its dependencies change.

jsx
const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
Q25. Difference between useMemo and useCallback?
useMemo caches a calculated value.

useCallback caches a function reference.

Q26. What is useContext?
It allows components to access shared context values without passing props through every intermediate component.

jsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

function Profile() {
  const theme = useContext(ThemeContext);

  return <h1>Theme: {theme}</h1>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Profile />
    </ThemeContext.Provider>
  );
}
Q27. What is useReducer?
useReducer manages state through a reducer function and dispatched actions.

It is useful for complex state transitions.

jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(
    reducer,
    { count: 0 }
  );

  return (
    <>
      <h2>{state.count}</h2>

      <button onClick={() => dispatch({ type: "increment" })}>
        +
      </button>

      <button onClick={() => dispatch({ type: "decrement" })}>
        -
      </button>
    </>
  );
}
Q28. What is a custom Hook?
A custom Hook is a reusable JavaScript function that uses other Hooks.

jsx
function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}
Q29. Can we use Hooks inside conditions?
No. Hooks must be called at the top level of functional components or custom Hooks, not inside conditions, loops or nested functions.

Q30. What is the cleanup function in useEffect?
Cleanup is used to remove subscriptions, clear timers and abort pending requests.

jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Running");
  }, 1000);

  return () => clearInterval(timer);
}, []);
3. Advanced React questions
Q31. What is prop drilling?
Passing data through multiple intermediate components to reach a deeply nested component.

Solutions: Context API, Redux Toolkit and component composition.

Q32. What is Redux?
Redux is a predictable state management library used to manage shared application state.

Its main concepts are:

Store: Holds application state.

Action: Describes what happened.

Reducer: Calculates the next state.

Dispatch: Sends an action to the store.

Selector: Reads state from the store.

Q33. What is Redux Toolkit?
Redux Toolkit is the recommended way to write Redux logic.

It provides:

configureStore

createSlice

createAsyncThunk

Simplified reducer and action creation.

Q34. What is the difference between Redux and Context API?
Redux Toolkit

Context API

External state management library

Built into React

Structured state management

Shares values across components

Middleware support

No built-in Redux-style middleware

Redux DevTools

No equivalent built-in state debugging

Useful for complex shared state

Useful for relatively simple shared state

Q35. What is React.memo?
React.memo is used to skip unnecessary re-rendering when component props remain unchanged.

jsx
const Child = React.memo(({ name }) => {
  console.log("Rendered");

  return <h1>{name}</h1>;
});
Q36. What is lazy loading?
Lazy loading means loading a component only when required.

jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Dashboard />
    </Suspense>
  );
}
Q37. What is code splitting?
Code splitting divides application JavaScript into smaller bundles so that users do not need to download the entire application initially.

It is commonly implemented using dynamic imports.

Q38. What is Suspense?
Suspense displays fallback UI while supported child resources are loading, such as lazy-loaded components.

jsx
<Suspense fallback={<p>Loading...</p>}>
  <Dashboard />
</Suspense>
Q39. What is reconciliation?
Reconciliation is the process React uses to compare the previous and new UI trees and determine the necessary updates.

Q40. What is React Fiber?
React Fiber is React's internal reconciliation architecture. It allows React to organize rendering work into units and prioritize updates.

Q41. What is an Error Boundary?
An Error Boundary catches rendering errors in its child component tree and displays fallback UI.

It does not catch errors from event handlers or ordinary asynchronous callbacks.

Q42. What is server-side rendering?
SSR means rendering HTML on the server before sending it to the browser.

Benefits:

Can improve initial content visibility.

Can improve SEO when implemented correctly.

Can reduce the amount of initial client-side rendering work.

Q43. What is hydration?
Hydration is the process of attaching React's event handling and behavior to HTML that was already rendered on the server.

Q44. Difference between CSR and SSR?
CSR

SSR

Rendering happens mainly in browser

Initial HTML rendered on server

Often requires JavaScript before content appears

Can deliver content earlier

Common in traditional SPAs

Common in frameworks such as Next.js

Search indexing depends on implementation

Can improve SEO when configured correctly

Q45. What is batching in React?
Batching means grouping multiple state updates into fewer rendering updates.

jsx
function App() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState("");

  function handleClick() {
    setCount(c => c + 1);
    setName("John");
  }

  return <button onClick={handleClick}>Update</button>;
}
Modern React supports automatic batching in more situations.

Q46. What is concurrent rendering?
Concurrent rendering is React's ability to prepare and prioritize UI updates without requiring all rendering work to block the browser continuously.

Q47. What is the difference between controlled and uncontrolled components?
Controlled: Input value is managed by React state.

Uncontrolled: Input value is managed by the DOM and accessed through a ref.

Q48. What is Strict Mode?
Strict Mode is a development-only tool that helps identify potential issues in React applications.

It can expose unsafe patterns and run additional checks, including an extra Effect setup/cleanup cycle in development.

Q49. What is React Portal?
Portals allow rendering a component into a DOM node outside its parent DOM hierarchy.

Useful for:

Modals.

Tooltips.

Dialogs.

Dropdown overlays.

jsx
import { createPortal } from "react-dom";

function Modal() {
  return createPortal(
    <div className="modal">Hello</div>,
    document.getElementById("modal-root")
  );
}
Q50. What is the difference between HOC and custom Hook?
HOC

Custom Hook

Function that takes a component

Function that uses Hooks

Returns an enhanced component

Returns reusable logic/data

Can create wrapper nesting

Does not require component wrappers

Used for component enhancement

Used for logic reuse

4. React scenario-based interview questions with answers
These are especially important for experienced React developers.

Q51. API is calling multiple times. How will you solve it?
Answer:

First, I will check the dependency array of useEffect. Then I will check whether state changes are causing additional requests or whether the component is mounting repeatedly.

I will also check React Strict Mode because it can run an additional Effect setup/cleanup cycle in development.

Example:

jsx
useEffect(() => {
  fetchUsers();
}, []);
For real applications, I will use proper cleanup and request cancellation.

Q52. How do you prevent unnecessary re-renders?
Answer:

I will:

Use React.memo for suitable child components.

Use useMemo for expensive calculations.

Use useCallback for callback references when useful.

Keep state close to the components that need it.

Avoid unnecessary state updates.

Use React DevTools Profiler to identify performance problems.

Q53. How do you implement search functionality?
Answer:

I will use a controlled input and debouncing.

jsx
function Search() {
  const [search, setSearch] = useState("");

  useEffect(() => {
    const timer = setTimeout(() => {
      if (search.trim()) {
        fetch(`/api/users?q=${encodeURIComponent(search)}`);
      }
    }, 500);

    return () => clearTimeout(timer);
  }, [search]);

  return (
    <input
      value={search}
      onChange={e => setSearch(e.target.value)}
      placeholder="Search..."
    />
  );
}
Debouncing waits until the user stops typing before triggering the search.

Q54. How do you pass data from child to parent?
Answer:

I will pass a callback function from parent to child.

jsx
function Parent() {
  const [message, setMessage] = useState("");

  return (
    <>
      <h2>{message}</h2>
      <Child updateMessage={setMessage} />
    </>
  );
}

function Child({ updateMessage }) {
  return (
    <button onClick={() => updateMessage("Hello Parent")}>
      Send Data
    </button>
  );
}
Q55. How do you implement protected routes?
Answer:

I will create a protected route that checks authentication status.

jsx
import { Navigate, Outlet } from "react-router-dom";

function ProtectedRoute() {
  const isAuthenticated = Boolean(
    localStorage.getItem("token")
  );

  return isAuthenticated
    ? <Outlet />
    : <Navigate to="/login" replace />;
}
Backend authorization is also required. A client-side route guard is not sufficient for security.

Q56. How do you handle API errors?
Answer:

I will use try-catch and maintain loading, error and success states.

jsx
async function fetchUsers() {
  try {
    setLoading(true);
    setError("");

    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("API failed");
    }

    const data = await response.json();
    setUsers(data);
  } catch (error) {
    setError(error.message);
  } finally {
    setLoading(false);
  }
}
Q57. How do you handle 10,000 records?
Answer:

I will use:

Pagination.

Infinite scrolling.

Virtualization.

Server-side filtering.

Efficient API responses.

For virtualization, libraries such as react-window can render only visible rows.

Q58. How do you prevent duplicate form submission?
Answer:

I will disable the submit button while the request is in progress and prevent concurrent submissions.

jsx
function Form() {
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();

    if (loading) return;

    try {
      setLoading(true);
      await fetch("/api/submit", {
        method: "POST"
      });
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <button disabled={loading}>
        {loading ? "Submitting..." : "Submit"}
      </button>
    </form>
  );
}
For critical operations, the backend should also support idempotency.

Q59. How do you handle expired tokens?
Answer:

When an API returns 401 Unauthorized because the token has expired, I will:

Check whether a refresh token mechanism exists.

Attempt to obtain a new access token.

Retry the original request if refreshing succeeds.

Redirect the user to login if refreshing fails.

I will coordinate simultaneous refresh requests to avoid multiple refresh operations.

Q60. How do you implement dependent dropdowns?
Answer:

For example, when a user selects a country, the state dropdown should load states belonging to that country.

jsx
function LocationForm() {
  const [country, setCountry] = useState("");
  const [states, setStates] = useState([]);

  useEffect(() => {
    if (!country) {
      setStates([]);
      return;
    }

    const controller = new AbortController();

    async function fetchStates() {
      const response = await fetch(
        `/api/states?country=${country}`,
        { signal: controller.signal }
      );

      const data = await response.json();
      setStates(data);
    }

    fetchStates().catch(error => {
      if (error.name !== "AbortError") {
        console.error(error);
      }
    });

    return () => controller.abort();
  }, [country]);

  return (
    <>
      <select
        value={country}
        onChange={e => setCountry(e.target.value)}
      >
        <option value="">Select Country</option>
        <option value="india">India</option>
        <option value="usa">USA</option>
      </select>

      <select>
        {states.map(state => (
          <option key={state.id} value={state.id}>
            {state.name}
          </option>
        ))}
      </select>
    </>
  );
}
Q61. How do you handle file uploads?
Answer:

I will use an input of type file, FormData and an API request.

jsx
async function uploadFile(file) {
  const formData = new FormData();

  formData.append("file", file);

  const response = await fetch("/api/upload", {
    method: "POST",
    body: formData
  });

  if (!response.ok) {
    throw new Error("Upload failed");
  }

  return response.json();
}
For upload progress, I can use XMLHttpRequest or a suitable HTTP client with progress callbacks.

Q62. How do you implement multiple API calls?
Answer:

If APIs are independent, I will use Promise.all().

javascript
async function fetchDashboard() {
  const [users, products, orders] = await Promise.all([
    fetch("/api/users").then(r => r.json()),
    fetch("/api/p
