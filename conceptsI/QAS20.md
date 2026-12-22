React.js Interview Questions for Full Stack Developers

Here is a comprehensive React.js interview preparation guide for a Full Stack Developer (React.js + Node.js + Express.js + MongoDB).

It covers questions commonly asked in fresher, 2–5 years, and senior-level interviews, with answers and practical coding examples.

1. React.js basic interview questions

1. What is React.js?

React.js is an open-source JavaScript library used to build user interfaces, especially single-page applications (SPAs).

Key features:

- Component-based architecture.
- Virtual DOM.
- Reusable components.
- One-way data flow.
- Hooks for state and lifecycle management.

2. What is the difference between React and JavaScript?

- JavaScript is a programming language.
- React is a JavaScript library for building user interfaces.
- JavaScript handles application logic.
- React helps build dynamic UI using components.

3. What is JSX?

JSX stands for JavaScript XML. It allows us to write HTML-like syntax inside JavaScript.

jsx

function App() {
  const name = "John";

  return <h1>Hello {name}</h1>;
}

4. What is the Virtual DOM?

Virtual DOM is a lightweight representation of the real DOM.

When state changes:

1. React creates a new Virtual DOM.
2. Compares it with the previous Virtual DOM.
3. Identifies the differences.
4. Updates the required parts of the real DOM.

5. What is the difference between props and state?

Props | State
Passed from parent | Managed inside component
Read-only | Can be updated
Used for data sharing | Used for dynamic data
Controlled by parent | Controlled by component

6. What are components in React?

Components are reusable building blocks of a React application.

Two common types:

- Functional components.
- Class components.

Modern React primarily uses functional components.

7. What is conditional rendering?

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

8. What is list rendering in React?

We use the map() method to render lists.

jsx

const users = ["John", "David", "Alex"];

function App() {
  return (
    <ul>
      {users.map((user, index) => (
        <li key={index}>{user}</li>
      ))}
    </ul>
  );
}

In production, prefer a unique, stable ID instead of an array index.

2. React Hooks interview questions

9. What is useState?

useState is used to manage component state.

jsx

import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </>
  );
}

10. What is useEffect?

useEffect is used to synchronize a component with external systems, such as APIs, subscriptions, and browser events.

jsx

import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => setUsers(data));
  }, []);

  return <div>{users.length} users found</div>;
}

11. What is the dependency array in useEffect?

- No dependency array: runs after every commit.
- Empty array []: runs after initial mount (with development Strict Mode caveats).
- [count]: runs when count changes.

12. What is useRef?

useRef stores a mutable value that persists across renders without triggering a re-render.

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

13. What is useMemo?

useMemo memoizes a calculated value to avoid unnecessary recalculation.

jsx

const result = useMemo(() => {
  return expensiveCalculation(numbers);
}, [numbers]);

14. What is useCallback?

useCallback memoizes a function reference between renders.

jsx

const handleClick = useCallback(() => {
  console.log("Button clicked");
}, []);

15. Difference between useMemo and useCallback?

useMemo | useCallback
Memoizes a value | Memoizes a function
Returns calculated result | Returns function reference
Used for expensive calculations | Useful for stable callbacks

16. What is useContext?

It allows components to access shared data without passing props through every intermediate component.

jsx

const UserContext = createContext();

function App() {
  return (
    <UserContext.Provider value="John">
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const user = useContext(UserContext);
  return <h1>{user}</h1>;
}

17. What is useReducer?

It manages complex state using a reducer function.

jsx

const reducer = (state, action) => {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "decrement":
      return { count: state.count - 1 };
    default:
      return state;
  }
};

const [state, dispatch] = useReducer(reducer, { count: 0 });

3. React advanced interview questions

18. What is React Fiber?
19. What is reconciliation in React?
20. What is React.memo?
21. What is prop drilling? How can you avoid it?
22. What is the difference between controlled and uncontrolled components?
23. What is lazy loading in React?
24. What is code splitting?
25. What are Higher-Order Components (HOC)?
26. What are custom hooks?
27. What is the difference between CSR, SSR, and SSG?
28. What is React Router?
29. What are protected routes?
30. What is the difference between Redux and Context API?
31. What is Redux Toolkit?
32. What is the purpose of StrictMode?
33. What is an Error Boundary?
34. What is the difference between useEffect and useLayoutEffect?
35. How do you optimize React application performance?

4. React practical coding interview questions

These are particularly important because interviewers often ask you to write code during technical rounds.

Important coding practice1. Create a counter with increment, decrement, and reset.

2. Create a Todo application with add, edit, and delete functionality.

3. Fetch API data and display it in a table.

4. Implement search functionality in a list.

5. Implement pagination.

6. Create a login and registration form with validation.

7. Create a reusable modal component.

8. Implement debouncing in a search input.

9. Implement infinite scrolling.

10. Create a shopping cart with add-to-cart and remove functionality.

11. Implement a password show/hide feature.

12. Create a dependent dropdown (Country → State → City).

5. Full Stack Developer: React + Node.js integration

These questions are important for full-stack interviews.

Question | What interviewer expects
How does React communicate with Node.js? | REST API / HTTP requests
How do you handle API errors? | try/catch and error states
How do you implement authentication? | JWT and secure cookies
How do you protect routes? | Authentication middleware and frontend guards
How do you upload files? | Multer and FormData
How do you handle CORS? | Backend CORS configuration
How do you connect MongoDB? | Mongoose
How do you implement pagination? | skip/limit or cursor pagination
How do you handle environment variables? | .env
How do you deploy a full-stack app? | Frontend and backend deployment

6. Real-world project-based interview questions

Interviewers often ask you to explain your project.

1. Explain your project architecture.
2. How does frontend communicate with backend?
3. Explain your login and registration flow.
4. How do you store JWT tokens?
5. How do you handle token expiration?
6. How do you implement role-based access?
7. How do you handle API loading and error states?
8. How do you optimize API response time?
9. How do you manage global state?
10. How do you handle large datasets?
11. How do you manage multiple API calls?
12. How do you prevent duplicate API requests?
13. How do you handle production errors?
14. How do you implement search, filter, and sorting?
15. How do you structure a scalable React project?

7. JavaScript questions asked in React interviews

Don't ignore JavaScript. Interviewers frequently test these concepts:

- var, let, and const.
- Hoisting.
- Closures.
- Promises.
- Async/await.
- Event loop.
- Callback functions.
- map(), filter(), and reduce().
- Spread and rest operators.
- Destructuring.
- Shallow copy vs deep copy.
- Debouncing vs throttling.
- Event bubbling and capturing.
- == vs ===.
- Synchronous vs asynchronous JavaScript.

8. Practice interview: Test your React knowledge

Try answering these questions without looking at the answers.

React interview quiz

0/5 answered

1. What happens when you update state using useState?

Only the variable changes

React schedules a re-render

The browser reloads

The component is deleted

2. Which hook is used to access a DOM element?

useMemo

useEffect

useRef

useCallback

3. What is the purpose of the key prop in lists?

CSS styling

Unique component identification during reconciliation

API authentication

State management

4. Which hook is used to memoize a calculated value?

useState

useMemo

useRef

useContext

5. Where should JWT authorization be validated?

Only in React

Only in localStorage

On the backend

In CSS

 Submit answers

9. Choose your interview preparation level

I can prepare a complete interview question-and-answer series with explanations and coding exercises.

Your preparation plan

Select your experience level.

Fresher

1–2 years

2–5 years experience 2–5 years

5+ years / Senior

Technology stack

MERN Stack MERN (MongoDB, Express, React, Node.js)

React + Node.js + SQL

React + .NET

React.js only

Preferred preparation

Questions with detailed answers Questions with detailed answers

Practical coding with solutions

Real-world project scenarios

Complete mock interview

 Start interview preparation
