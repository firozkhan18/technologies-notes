# React JS Interview Questions with Scenario-Based Questions

Here is a comprehensive React interview preparation guide covering basic, intermediate, advanced, practical coding, and real-world scenario-based questions. These questions are useful for React developer interviews, especially for candidates with 1–5 years of experience.

## 1. React basic interview questions

1. What is React, and why do we use it?
2. What are the main features of React?
3. What is the difference between React and JavaScript?
4. What is JSX? Can we use React without JSX?
5. What is the Virtual DOM?
6. How does the Virtual DOM work?
7. What is the difference between Virtual DOM and Real DOM?
8. What are components in React?
9. What is the difference between functional and class components?
10. What are props in React?
11. What is state in React?
12. What is the difference between props and state?
13. What is one-way data binding?
14. What is conditional rendering?
15. What is list rendering?
16. Why do we use keys in React?
17. What is React Fragment?
18. What is the purpose of `useState`?
19. What is the purpose of `useEffect`?
20. What is the difference between `onClick` and `onclick`?

## 2. React Hooks interview questions

1. What are React Hooks?
2. Why were Hooks introduced?
3. Explain `useState` with an example.
4. Explain `useEffect` with an example.
5. What is the difference between `useEffect` and `useLayoutEffect`?
6. What is `useRef`?
7. What is the difference between `useRef` and `useState`?
8. What is `useMemo`?
9. What is `useCallback`?
10. What is `React.memo`?
11. What is `useContext`?
12. What is a custom Hook?
13. Can we call Hooks inside conditions or loops?
14. What happens when the dependency array of `useEffect` is empty?
15. What happens if we don't provide a dependency array?
16. How do you prevent unnecessary API calls in `useEffect`?
17. What is the cleanup function in `useEffect`?

## 3. Advanced React interview questions

1. What is prop drilling?
2. How can you avoid prop drilling?
3. What is Context API?
4. What is Redux, and why do we use it?
5. What is the difference between Redux and Context API?
6. What is Redux Toolkit?
7. What is middleware in Redux?
8. What is lazy loading?
9. What is code splitting?
10. What is React Suspense?
11. What are Higher-Order Components (HOC)?
12. What are controlled and uncontrolled components?
13. What is reconciliation in React?
14. What is React Fiber?
15. What is error boundary?
16. What is server-side rendering (SSR)?
17. What is hydration?
18. What is the difference between CSR and SSR?
19. What is batching in React?
20. What is concurrent rendering?

## 4. Scenario-based React interview questions

These are particularly important because interviewers often want to understand how you solve real-world development problems.

### Scenario 1: API call executes multiple times

Question: You have written an API call inside `useEffect`, but the API is getting called multiple times. How will you fix it?

Expected answer:

- Check the dependency array.
- Avoid unnecessary state dependencies.
- Check whether React Strict Mode is enabled in development.
- Use proper cleanup and request cancellation where needed.

Example:

jsx

```jsx
import { useEffect, useState } from "react";

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
          { signal: controller.signal }
        );

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    fetchUsers();

    return () => controller.abort();
  }, []);

  return <div>{users.length} users found</div>;
}
```

### Scenario 2: Child component is re-rendering unnecessarily

Question: Your parent component updates its state, and the child component also re-renders even though its props have not changed. How will you optimize it?

Expected answer:

- Use `React.memo`.
- Use `useCallback` for function props.
- Use `useMemo` for expensive calculations.
- Avoid unnecessary state updates.

jsx

```jsx
import React, { memo, useState } from "react";

const Child = memo(({ name }) => {
  console.log("Child rendered");

  return <h2>{name}</h2>;
});

function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>
        {count}
      </button>

      <Child name="React Developer" />
    </>
  );
}
```

### Scenario 3: Search functionality with API

Question: You have a search input. Whenever the user types something, an API is called. How will you avoid calling the API on every keystroke?

Expected answer: Use debouncing.

jsx

```jsx
import { useEffect, useState } from "react";

function Search() {
  const [search, setSearch] = useState("");

  useEffect(() => {
    if (!search.trim()) return;

    const timer = setTimeout(async () => {
      const response = await fetch(
        `/api/users?search=${encodeURIComponent(search)}`
      );

      const data = await response.json();
      console.log(data);
    }, 500);

    return () => clearTimeout(timer);
  }, [search]);

  return (
    <input
      value={search}
      onChange={e => setSearch(e.target.value)}
      placeholder="Search users"
    />
  );
}
```

### Scenario 4: API response arrives in the wrong order

Question: A user searches for "React" and immediately searches for "JavaScript". The JavaScript response arrives first, but the React response arrives later and overwrites the latest results. How will you handle this?

Expected answer:

Use `AbortController` to cancel the previous request or use a request identifier to ignore stale responses.

### Scenario 5: Parent-to-child and child-to-parent communication

Question: You have two components. The parent needs to send data to the child, and the child needs to update the parent. How will you implement this?

Expected answer:

- Parent to child: Props.
- Child to parent: Callback function passed through props.

jsx

```jsx
function Parent() {
  const [message, setMessage] = useState("");

  return (
    <Child
      message={message}
      updateMessage={setMessage}
    />
  );
}

function Child({ message, updateMessage }) {
  return (
    <>
      <h3>{message}</h3>

      <button onClick={() => updateMessage("Hello Parent")}>
        Update Parent
      </button>
    </>
  );
}
```

### Scenario 6: Login and authentication

Question: You are developing a React application. After login, the user should access the dashboard, but without login, the user should be redirected to the login page. How will you implement this?

Expected answer:

- Maintain authentication state.
- Store and manage authentication credentials securely.
- Create protected routes.
- Check authentication before rendering protected pages.
- Redirect unauthenticated users to login.

### Scenario 7: Large list rendering

Question: Your application has 10,000 records, and rendering all records makes the page slow. How will you optimize it?

Expected answer:

- Implement pagination.
- Use infinite scrolling.
- Use virtualization libraries such as `react-window`.
- Avoid unnecessary re-renders.
- Optimize API responses.

### Scenario 8: Form validation

Question: You have a registration form with name, email, password, and confirm password. How will you validate it?

Expected answer:

- Use controlled inputs.
- Validate required fields.
- Validate email format.
- Validate password requirements.
- Check whether passwords match.
- Display validation errors.

### Scenario 9: Global state management

Question: Your application has a login component, navbar, dashboard, and profile component. All need user information. How will you share the data?

Expected answer:

Use Context API or Redux Toolkit depending on application complexity and state requirements.

### Scenario 10: Component unmounting

Question: You start a timer or API request inside a component. The user navigates to another page before it finishes. How will you prevent memory leaks or unwanted updates?

Expected answer:

Use `useEffect` cleanup to clear timers and abort requests.

## 5. Practical React coding interview questions

These are common hands-on coding exercises.

| No. | Coding question | Difficulty |
| --- | --- | --- |
| 1 | Create a counter using useState | Easy |
| 2 | Create show/hide password functionality | Easy |
| 3 | Reverse a string | Easy |
| 4 | Remove duplicate elements from an array | Easy |
| 5 | Create a search filter | Medium |
| 6 | Implement debouncing | Medium |
| 7 | Fetch and display API data | Medium |
| 8 | Create pagination | Medium |
| 9 | Create a todo application | Medium |
| 10 | Create a dynamic form | Medium |
| 11 | Implement infinite scrolling | Advanced |
| 12 | Create a reusable custom Hook | Advanced |
| 13 | Implement authentication and protected routes | Advanced |
| 14 | Optimize unnecessary re-renders | Advanced |
| 15 | Build a shopping cart using Redux Toolkit | Advanced |

## 6. JavaScript questions frequently asked in React interviews

1. What is the difference between `var`, `let`, and `const`?
2. What is hoisting?
3. What is closure?
4. What is the difference between `map()`, `filter()`, and `reduce()`?
5. What is the difference between `==` and `===`?
6. What are promises?
7. What is async/await?
8. What is event bubbling?
9. What is event delegation?
10. What is destructuring?
11. What is spread and rest operator?
12. What is the difference between shallow copy and deep copy?
13. What is the difference between null and undefined?
14. What is the difference between synchronous and asynchronous JavaScript?
15. What is the difference between debounce and throttle?

## 7. Real-world project-based interview scenarios

Interviewers may ask you to explain how you would develop these features:

- E-commerce application: Product listing, search, filtering, cart, checkout and payment integration.
- Admin dashboard: Dynamic tables, sorting, filtering, pagination and charts.
- Social media application: Posts, comments, likes, authentication and infinite scrolling.
- Employee management system: CRUD operations, form validation, role-based access and API integration.
- Real-time application: Notifications, WebSockets and live data updates.

## 8\. Important questions with short answers

| Question | Short answer |
| --- | --- |
| Why use keys? | To help React identify list elements efficiently. |
| Why use useMemo? | To cache expensive calculation results. |
| Why use useCallback? | To cache function references. |
| Why use useRef? | To retain mutable values without triggering renders. |
| Why use React.memo? | To skip unnecessary component renders when props are unchanged. |
| What is prop drilling? | Passing props through multiple intermediate components. |
| What is lazy loading? | Loading components only when needed. |
| What is reconciliation? | React's process of comparing UI changes and updating the DOM. |
| What is a custom Hook? | A reusable function that uses React Hooks. |
| What is Strict Mode? | A development tool that helps identify potential problems. |

## 9\. Let's practice a React interview

I can also conduct a mock interview where I ask one question at a time, just like a real interviewer, evaluate your answer, and explain the correct answer.

## React mock interview

1\. What is your experience level?

Fresher

1–2 years

2-3 years 2–3 years

3–5 years

5+ years

2\. Which topics do you want?

React fundamentals

Advanced React and Hooks

Mixed React + JavaScript React + JavaScript

Only scenario-based questions

Complete frontend interview

3\. Interview format

One question at a time One question at a time

Questions with answers

Practical coding round

 Start React Interview

My recommendation: Prepare Hooks, API integration, state management, performance optimization, JavaScript fundamentals, and real-world debugging scenarios. These are particularly important in practical React developer interviews.
