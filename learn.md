# Frontend Learning Notes

A Java backend engineer's guide to this React project. Every concept is explained with a Java/Spring Boot analogy.

---

## The Stack

| Tool | What it is | Java Equivalent |
|------|-----------|-----------------|
| **Vite** | Build tool + dev server | Maven + Spring Boot DevTools (hot reload) |
| **React** | UI library | A templating engine (like Thymeleaf), but reactive |
| **TypeScript** | Typed JavaScript | Java — static types, interfaces, generics |
| **Tailwind CSS** | Utility CSS classes | Inline styles, but with a design system |
| **React Router** | Client-side routing | Spring MVC `@RequestMapping` / `@GetMapping`, but in the browser |
| **npm** | Package manager | Maven (`pom.xml` = `package.json`) |
| **ESLint** | Linter | Checkstyle / SonarLint |
| **Prettier** | Code formatter | Google Java Format / IntelliJ auto-format |

---

## Folder Structure

```
IdVerse-Web/
│
├── index.html              ← The single HTML file served to the browser (like web.xml — entry point)
├── vite.config.ts          ← Build config (like pom.xml build plugins)
├── package.json            ← Dependency manifest + scripts (like pom.xml)
├── tsconfig.json           ← TypeScript compiler config (like javac flags)
├── eslint.config.js        ← Linter config (like checkstyle.xml)
├── .prettierrc             ← Formatter config
│
├── public/                 ← Static assets served as-is (like /resources/static in Spring Boot)
│   └── favicon.svg
│
└── src/                    ← All application code (like src/main/java/)
    ├── main.tsx            ← App entry point — like your main() in SpringApplication.run()
    ├── index.css           ← Global styles (applied everywhere)
    ├── App.tsx             ← Root component — like your top-level @RestController
    ├── App.css             ← Styles scoped to App.tsx
    └── assets/             ← Images, SVGs imported directly in code
```

As the app grows, you'll add these folders under `src/`:

```
src/
├── pages/          ← One component per route (like @Controller classes)
├── components/     ← Reusable UI pieces (like @Component utility classes)
├── hooks/          ← Reusable stateful logic (like @Service classes)
├── api/            ← Fetch calls to your backend (like a Feign client / RestTemplate layer)
└── types/          ← Shared TypeScript interfaces (like your DTO/model classes)
```

---

## Key Files Explained

### `src/main.tsx` — Entry point
Like `SpringApplication.run(App.class, args)`. Boots the app and mounts it into `index.html`. Rarely edited after setup.

```tsx
createRoot(document.getElementById('root')!).render(
  <BrowserRouter>   // ← Like a DispatcherServlet wrapping all routes
    <App />         // ← Your root component
  </BrowserRouter>
)
```

### `src/App.tsx` — Root component / router
Where you define routes — like your `@RequestMapping` definitions in a Spring controller:

```tsx
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/dashboard" element={<Dashboard />} />
  <Route path="/users/:id" element={<UserPage />} />   {/* :id = @PathVariable */}
</Routes>
```

### `src/index.css` — Global styles
Applied across the whole app. The key line:
```css
@import "tailwindcss";   /* makes all Tailwind utility classes available */
```

---

## NPM Scripts

Like Maven lifecycle goals (`mvn compile`, `mvn package`):

```bash
npm run dev      # start local server at localhost:5173 — like mvn spring-boot:run
npm run build    # compile to /dist/ for deployment — like mvn package
npm run lint     # check for code issues — like mvn checkstyle:check
npm run format   # auto-format all files — like running Google Java Format
```

---

## React Fundamentals

### Components — Classes with a render method

In Java, a class encapsulates data and behavior. In React, a **component** is a function that encapsulates UI. Think of it as a class where the entire body is the `render()` method.

```tsx
// React component — like a class whose only job is rendering HTML
function UserCard({ name, email }: { name: string; email: string }) {
  return (
    <div className="p-4 border rounded">
      <h1>{name}</h1>
      <p>{email}</p>
    </div>
  )
}

// Java mental model:
// class UserCard {
//   String name; String email;          // ← props (passed in like constructor args)
//   String render() { return "<div>..." }
// }
```

### Props — Constructor arguments / final fields
Props are the inputs to a component — like constructor arguments or `@Value` injected fields. They flow **one way**: parent → child. You cannot modify them (immutable, like `final` fields).

```tsx
// Parent passes props down
<UserCard name="Nikhil" email="nikhil@example.com" />

// Child receives them — typed like a Java record/DTO
function UserCard({ name, email }: { name: string; email: string }) { ... }
```

### File extensions
| Extension | Contains | Java Equivalent |
|-----------|---------|----------------|
| `.ts` | TypeScript only (logic, types) | `.java` |
| `.tsx` | TypeScript + JSX (UI components) | `.java` with a `render()` method |

---

## Tailwind CSS

Instead of writing separate CSS files, you apply utility classes directly on elements. Like putting style annotations inline instead of in a separate config.

```tsx
// Without Tailwind — separate CSS file needed
<div class="card">Hello</div>

// With Tailwind — styles are declared inline via class names
<div className="flex items-center gap-4 p-6 bg-white rounded-lg shadow">Hello</div>
```

Common classes:
| Class | What it does |
|-------|-------------|
| `flex` | `display: flex` (horizontal row layout) |
| `p-4` | padding: 1rem on all sides |
| `mt-2` | margin-top: 0.5rem |
| `text-lg` | larger font size |
| `rounded` | border-radius (rounded corners) |
| `bg-white` | white background |
| `hidden` | `display: none` |
| `w-full` | width: 100% |
| `text-red-500` | red text color |

**Read more:**
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [Tailwind v4 What's New](https://tailwindcss.com/blog/tailwindcss-v4)

---

## React Router

Handles navigation without a full page reload — the browser manages it entirely, no HTTP request hits your server. Like Spring MVC `@GetMapping` but resolved client-side.

```tsx
import { Routes, Route, Link, useNavigate, useParams } from 'react-router-dom'

// Define routes — like @GetMapping("/users/{id}")
<Routes>
  <Route path="/users/:id" element={<UserPage />} />
</Routes>

// Read URL params — like @PathVariable
const { id } = useParams()

// Navigate programmatically — like ResponseEntity with a redirect
const navigate = useNavigate()
navigate('/dashboard')

// Render a link (no page reload — unlike a plain <a> tag)
<Link to="/dashboard">Go to Dashboard</Link>
```

**Read more:**
- [React Router Docs](https://reactrouter.com/start/library/installation)
- [React Router Tutorial](https://reactrouter.com/tutorials/address-book)

---

## TypeScript in React

TypeScript is Java-level typing for JavaScript. You already know the mindset — define interfaces/types, use them everywhere.

```tsx
// Interface — exactly like a Java interface or DTO record
interface User {
  id: string
  name: string
  email: string
}

// Type your component props — like a typed method signature
function UserCard({ user }: { user: User }) {
  return <div>{user.name}</div>
}

// Generics work the same as Java
const [users, setUsers] = useState<User[]>([])
//                                  ^^^^^^^^ — like List<User> in Java
```

**Read more:**
- [TypeScript for Java/C# Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

---

## State — Instance Fields That Trigger Re-render

`useState` is how you store data that changes over time inside a component. Think of it as an instance field, except mutating it automatically triggers a UI re-render (like a `@Observable` field in a reactive framework).

**Key rule:** Never mutate state directly — always use the setter. Like using a setter method instead of directly assigning a `private` field.

```tsx
import { useState } from 'react'

function Counter() {
  // [currentValue, setterMethod] — like: private int count; setCount(n) {...}
  const [count, setCount] = useState(0)

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  )
}
```

**Read more:**
- [useState — React Docs](https://react.dev/reference/react/useState)
- [Thinking in React](https://react.dev/learn/thinking-in-react)

---

## useEffect — @PostConstruct + Lifecycle Callbacks

`useEffect` runs code in response to component lifecycle events. The most common use is running something after the component first appears on screen — like `@PostConstruct` in Spring.

```tsx
import { useState, useEffect } from 'react'

function UserList() {
  const [users, setUsers] = useState<User[]>([])

  useEffect(() => {
    // Runs after component mounts — like @PostConstruct
    fetch('https://api.yourbackend.com/users')
      .then(res => res.json())
      .then(data => setUsers(data))
  }, [])  // ← empty array = run once on mount (no dependencies to watch)

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>  // key = like a Map key for React to track items
      ))}
    </ul>
  )
}
```

The second argument (the array) controls when the effect re-runs:
| Second arg | When it runs | Java analogy |
|------------|-------------|--------------|
| `[]` | Once on mount | `@PostConstruct` |
| `[userId]` | On mount + every time `userId` changes | A `@EventListener` watching a field |
| _(omitted)_ | After every render | Runs always — rarely what you want |

**Read more:**
- [useEffect — React Docs](https://react.dev/reference/react/useEffect)
- [Data Fetching Patterns](https://react.dev/learn/synchronizing-with-effects)
