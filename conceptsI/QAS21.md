React.js Full Stack Developer Interview Questions with Answers

Below are important React.js interview questions with answers, explanations, and practical examples. These are useful for 1–5 years of Full Stack Developer experience (MERN Stack).

1. React.js basic questions and answers

1. What is React.js?

React.js is an open-source JavaScript library developed by Meta for building user interfaces.

Main features:

- Component-based architecture.
- Virtual DOM.
- Reusable components.
- One-way data binding.
- Hooks.
- Declarative UI.

2. What is the Virtual DOM?

Virtual DOM is a lightweight JavaScript representation of the actual DOM.

When state or props change:

1. React renders a new UI representation.
2. React compares it with the previous representation (reconciliation).
3. React determines the necessary changes.
4. React commits the updates to the real DOM.

Benefit: It helps React efficiently update the UI.

3. What is JSX?

JSX stands for JavaScript XML. It allows developers to write HTML-like syntax inside JavaScript.

jsx

function App() {
  const name = "Rahul";

  return <h1>Hello {name}</h1>;
}

export default App;

4. What are components in React?

Components are reusable and independent building blocks of a React application.

There are two traditional types:

- Functional components.
- Class components.

Example:

jsx

function Header() {
  return <h1>Welcome to React</h1>;
}

function App() {
  return <Header />;
}

5. What is the difference between props and state?

Props | State
Passed from parent component | Managed inside component
Read-only | Updated using state setters
Used to pass data | Used to manage dynamic data
Parent controls the value | Component manages the value

6. What is one-way data binding?

In React, data generally flows from parent components to child components through props.

Child components cannot directly modify the parent's props. They can request changes through callback functions.

7. What is conditional rendering?

Conditional rendering means displaying components based on conditions.

jsx

function App() {
  const isLoggedIn = true;

  return (
    <div>
      {isLoggedIn ? <h1>Dashboard</h1> : <h1>Login</h1>}
    </div>
  );
}

8. What is React Router?

React Router is a library used for navigation between pages in a React application without requiring a full browser page reload.

jsx

import { BrowserRouter, Routes, Route } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}

2. React Hooks interview questions and answers

9. What is useState?

useState is a React Hook used to manage state in functional components.

jsx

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

Interview explanation: Whenever state changes, React schedules a re-render of the component.

10. What is useEffect?

useEffect is used to synchronize a component with external systems, such as APIs, event listeners, and subscriptions.

Example:

jsx

import { useEffect, useState } from "react";

function Users() {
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

11. What are the different dependency arrays in useEffect?

Syntax | Behaviour
useEffect(() => {}) | Runs after every commit
useEffect(() => {}, []) | Runs after initial mount
useEffect(() => {}, [count]) | Runs when count changes

Note: React Strict Mode may run an additional setup and cleanup cycle in development.

12. What is useRef?

useRef is used to store mutable values that persist between renders without triggering a re-render.

Example:

jsx

import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  const handleClick = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>Focus</button>
    </>
  );
}

13. What is useMemo?

useMemo is used to memoize the result of an expensive calculation.

jsx

const total = useMemo(() => {
  return products.reduce(
    (sum, product) => sum + product.price,
    0
  );
}, [products]);

Benefit: Avoids repeating expensive calculations when dependencies haven't changed.

14. What is useCallback?

useCallback is used to cache a function reference between renders.

jsx

const handleClick = useCallback(() => {
  console.log("Button clicked");
}, []);

It is useful when passing callbacks to memoized child components.

15. Difference between useMemo and useCallback?

useMemo | useCallback
Memoizes calculated values | Memoizes function references
Returns a value | Returns a function
Used for expensive calculations | Used for stable callbacks

16. What is useContext?

useContext allows components to access shared data without passing props through multiple intermediate components.

Example:

jsx

import { createContext, useContext } from "react";

const UserContext = createContext();

function App() {
  return (
    <UserContext.Provider value="Rahul">
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const user = useContext(UserContext);

  return <h1>{user}</h1>;
}

17. What is useReducer?

useReducer is a Hook used to manage complex state logic.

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
  const [state, dispatch] = useReducer(reducer, {
    count: 0
  });

  return (
    <>
      <h2>{state.count}</h2>
      <button onClick={() => dispatch({ type: "increment" })}>
        Increment
      </button>
    </>
  );
}

3. Advanced React.js interview questions

18. What is React.memo?

React.memo is a higher-order component that can prevent unnecessary re-renders when a component receives the same props.

jsx

const User = React.memo(function User({ name }) {
  return <h2>{name}</h2>;
});

19. What is prop drilling?

Prop drilling means passing data through multiple intermediate components to reach a deeply nested child.

Solutions:

- Context API.
- Redux.
- Zustand.
- Component composition.

20. What are controlled components?

Controlled components are form elements whose values are controlled by React state.

jsx

function Login() {
  const [email, setEmail] = useState("");

  return (
    <input
      value={email}
      onChange={e => setEmail(e.target.value)}
    />
  );
}

21. What are uncontrolled components?

Uncontrolled components manage their own form values through the DOM. React can access the value using a ref.

jsx

function Login() {
  const inputRef = useRef(null);

  const handleSubmit = () => {
    console.log(inputRef.current.value);
  };

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}

22. What are custom Hooks?

Custom Hooks are JavaScript functions that use React Hooks to reuse stateful logic across components.

Example:

jsx

function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(prev => prev + 1);
  };

  return { count, increment };
}

Usage:

jsx

function App() {
  const { count, increment } = useCounter();

  return (
    <>
      <h2>{count}</h2>
      <button onClick={increment}>Add</button>
    </>
  );
}

23. What is lazy loading?

Lazy loading means loading components only when they are required.

jsx

import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

function App() {
  return (
    <Suspense fallback={<h2>Loading...</h2>}>
      <Dashboard />
    </Suspense>
  );
}

24. What is code splitting?

Code splitting divides a large JavaScript bundle into smaller chunks that can be loaded when needed.

Benefits:

- Reduces initial bundle size.
- Improves initial loading performance.
- Loads only required code.

25. What is an Error Boundary?

An Error Boundary catches rendering errors in its child component tree and displays fallback UI.

Traditional Error Boundaries are implemented using class components.

jsx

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

4. JavaScript interview questions and answers

26. Difference between var, let, and const?

var | let | const
Function scoped | Block scoped | Block scoped
Can redeclare | Cannot redeclare in same scope | Cannot redeclare in same scope
Can reassign | Can reassign | Cannot reassign
Hoisted and initialized as undefined | Hoisted but in TDZ | Hoisted but in TDZ

27. What is closure?

A closure is created when an inner function remembers and accesses variables from its outer function even after the outer function has finished executing.

javascript

function outer() {
  let count = 0;

  return function inner() {
    count++;
    console.log(count);
  };
}

const counter = outer();

counter(); // 1
counter(); // 2

28. What is a Promise?

A Promise represents the eventual completion or failure of an asynchronous operation.

It has three states:

- Pending.
- Fulfilled.
- Rejected.

javascript

const promise = new Promise((resolve, reject) => {
  resolve("Success");
});

promise.then(result => console.log(result));

29. What is async/await?

Async/await provides a cleaner way to work with Promises.

javascript

async function getUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}

30. What is the difference between map, filter, and reduce?

javascript

const numbers = [1, 2, 3, 4, 5];

// map: transform elements
const doubled = numbers.map(n => n * 2);

// filter: select elements
const even = numbers.filter(n => n % 2 === 0);

// reduce: calculate one accumulated result
const sum = numbers.reduce((total, n) => total + n, 0);

Results:

- map: [2, 4, 6, 8, 10]
- filter: [2, 4]
- reduce: 15

31. What is event bubbling?

Event bubbling means an event starts at the target element and propagates upward through its parent elements.

javascript

function handleParent() {
  console.log("Parent clicked");
}

function handleChild(e) {
  e.stopPropagation();
  console.log("Child clicked");
}

stopPropagation() prevents the event from continuing to propagate.

32. What is debouncing?

Debouncing delays the execution of a function until a specified time has passed without another call.

Example: Search input.

javascript

function debounce(fn, delay) {
  let timer;

  return (...args) => {
    clearTimeout(timer);

    timer = setTimeout(() => {
      fn(...args);
    }, delay);
  };
}

Use cases: Search suggestions, API calls, input validation.

5. React + Node.js + MongoDB full stack questions

33. How does React communicate with Node.js?

React communicates with Node.js backend through HTTP requests using Fetch or Axios.

Example:

React frontend:

javascript

const response = await fetch(
  "http://localhost:5000/api/users"
);

const users = await response.json();

Node.js backend:

javascript

app.get("/api/users", async (req, res) => {
  const users = await User.find();

  res.status(200).json(users);
});

34. What is JWT authentication?

JWT stands for JSON Web Token.

It is commonly used for authentication and authorization.

Authentication flow:

1. User enters email and password.
2. React sends credentials to backend.
3. Backend verifies credentials.
4. Backend creates a JWT.
5. Token is sent to the client, commonly using a secure HTTP-only cookie.
6. Client sends the cookie with subsequent requests.
7. Backend verifies the token before allowing access.

35. What is middleware in Express.js?

Middleware is a function that executes during the request-response lifecycle.

Example:

javascript

const authMiddleware = (req, res, next) => {
  console.log("Authentication middleware");

  next();
};

app.get("/dashboard", authMiddleware, (req, res) => {
  res.send("Dashboard");
});

36. What is CORS?

CORS stands for Cross-Origin Resource Sharing.

It allows a browser to access resources from another origin when the server permits it.

Example:

javascript

const cors = require("cors");

app.use(cors({
  origin: "http://localhost:5173"
}));

37. What is MongoDB?

MongoDB is a NoSQL document-oriented database that stores information in BSON documents.

Example:

javascript

{
  name: "Rahul",
  email: "rahul@gmail.com",
  age: 25
}

38. What is Mongoose?

Mongoose is an ODM (Object Data Modeling) library for MongoDB and Node.js.

It provides:

- Schema definitions.
- Model creation.
- Validation.
- CRUD operations.
- Query helpers.

39. What is the difference between SQL and MongoDB?

SQL | MongoDB
Relational database | Document database
Tables | Collections
Rows | Documents
Fixed schema in typical relational designs | Flexible document structure
SQL queries | MongoDB query language

40. How do you handle API errors in React?

jsx

const [users, setUsers] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState("");

const fetchUsers = async () => {
  try {
    setLoading(true);
    setError("");

    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Unable to fetch users");
    }

    const data = await response.json();
    setUsers(data);

  } catch (err) {
    setError(err.message);
  } finally {
    setLoading(false);
  }
};

6. Practical React coding interview questions with answers

These are frequently asked in technical coding rounds.

41. Create a search filter

jsx

import { useState } from "react";

function SearchApp() {
  const [search, setSearch] = useState("");

  const users = ["Rahul", "Amit", "John", "David"];

  const filteredUsers = users.filter(user =>
    user.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <>
      <input
        value={search}
        onChange={e => setSearch(e.target.value)}
        placeholder="Search user"
      />

      {filteredUsers.map(user => (
        <p key={user}>{user}</p>
      ))}
    </>
  );
}

42. Create a Todo application

jsx

import { useState } from "react";

function TodoApp() {
  const [todo, setTodo] = useState("");
  const [todos, setTodos] = useState([]);

  const addTodo = () => {
    if (!todo.trim()) return;

    setTodos(prev => [
      ...prev,
      { id: Date.now(), text: todo }
    ]);

    setTodo("");
  };

  const deleteTodo = id => {
    setTodos(prev => prev.filter(item => item.id !== id));
  };

  return (
    <>
      <input
        value={todo}
        onChange={e => setTodo(e.target.value)}
      />

      <button onClick={addTodo}>Add</button>

      {todos.map(item => (
        <div key={item.id}>
          {item.text}
          <button onClick={() => deleteTodo(item.id)}>
            Delete
          </button>
        </div>
      ))}
    </>
  );
}

43. How do you implement pagination?

Pagination divides large datasets into smaller pages.

jsx

const [page, setPage] = useState(1);

const itemsPerPage = 5;

const startIndex = (page - 1) * itemsPerPage;

const currentItems = users.slice(
  startIndex,
  startIndex + itemsPerPage
);

For large datasets, backend pagination is preferable.

44. How do you optimize React performance?

Important techniques:

1. Use React.memo where useful.
2. Use useMemo for expensive calculations.
3. Use useCallback for stable function references where useful.
4. Implement lazy loading.
5. Use pagination or virtualization for large lists.
6. Avoid unnecessary state updates.
7. Keep state close to where it is used.
8. Optimize API requests.
9. Use proper unique keys.
10. Analyze performance using React DevTools Profiler.

7. Most important questions to prepare before an interview

Priority | Topic
High | useState and useEffect
High | Props vs State
High | Virtual DOM
High | useMemo vs useCallback
High | API integration
High | JWT authentication
High | Redux Toolkit
High | React Router
High | Node.js middleware
High | MongoDB CRUD
Medium | Custom Hooks
Medium | Error Boundaries
Medium | Lazy loading
Medium | Debouncing and throttling
Medium | Performance optimization

8. Real interview questions: Project explanation

Be ready to answer these questions in detail:

1. Explain your current project architecture.
2. What was your role in the project?
3. How did you integrate frontend and backend?
4. How did you implement login and registration?
5. How did you manage global state?
6. How did you implement protected routes?
7. How did you handle API errors?
8. How did you implement pagination and search?
9. How did you manage user roles and permissions?
10. What challenging issue did you solve in your project?

My recommendation: Prepare Hooks, JavaScript fundamentals, API integration, authentication, CRUD operations, Redux Toolkit, and project explanation thoroughly. These topics form a strong foundation for full-stack React interviews.

I can also conduct a realistic technical interview, asking you one question at a time and evaluating your answers like an interviewer.
