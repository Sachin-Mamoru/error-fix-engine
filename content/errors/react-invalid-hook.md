# React Error: Invalid hook call – Hooks can only be called inside a function component
> Encountering the Invalid hook call error means React has lost track of your component context; this guide explains how to fix it.

## What This Error Means

When you see the infamous `Invalid hook call` error in your React application, it halts your runtime execution completely. React throws this when a hook like `useState`, `useEffect`, or a custom hook is invoked outside of a React function component or a custom hook definition. 

In my experience building complex integration dashboards, this usually surfaces immediately after a dependency upgrade or when refactoring shared utility logic. React relies on a stable call stack and an internal dispatcher to associate state with the correct component instance. If you break the structural rules of hooks, that dispatcher is `null`, and React crashes out with this runtime exception.

## Why It Happens

React hooks are not standard JavaScript functions. They are deeply tied to React's internal reconciler and fiber tree. Under the hood, React maintains an array of state cells for every component instance, tracking them strictly by the order in which the hooks are called during execution. 

If you call a hook inside a regular JavaScript utility function, a class component method, an event handler, or conditionally inside a loop, you violate this ordering contract. React cannot determine which component instance owns the state update, leading directly to the invalid hook call failure.

## Common Causes

In my production debugging sessions, I see this error pop up due to a few recurrent anti-patterns:

1. **Mismatched React Versions:** Having multiple copies of `react` loaded in your node_modules tree (often caused by monorepo setups, symlinks, or poorly configured npm packages).
2. **Class Components:** Accidentally using hooks like `useState` inside an ES6 class component.
3. **Conditional Invocations:** Placing hooks inside `if` statements, loops, or nested callback functions.
4. **Non-Component Utility Files:** Calling hooks in standalone helper files that do not start with the required `use` naming convention.

## Step-by-Step Fix

When I encounter this in the wild, I follow a strict diagnostic procedure to isolate and resolve the issue quickly.

1. **Check your Node modules for duplicate React instances.** Run the following command in your terminal to inspect your dependency tree:
   ```bash
   npm ls react
   ```
   If you see multiple versions of `react` listed, you have a dependency clash.

2. **Deduplicate your dependencies.** If you are using npm or yarn, force a resolution or clean your lockfile and reinstall your node modules:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Inspect the stack trace.** Look at the browser console error stack to pinpoint the exact file and line number where the hook was invoked. Verify that the file name starts with an uppercase letter (for components) or `use` (for custom hooks).

4. **Refactor class components to function components.** If you are migrating legacy code, ensure you have removed all class structures if you intend to use hooks.

5. **Move hooks to the top level.** Ensure all hook calls happen at the very top level of your React function component, before any conditional return statements.

## Code Examples

Here are concise, copy-paste ready examples contrasting incorrect usage with the correct implementation.

Incorrect usage (calling a hook inside a regular helper function):
```javascript
// INCORRECT
import { useState } from 'react';

export function fetchUserData() {
  // This will throw the Invalid hook call error
  const [user, setUser] = useState(null);
  return user;
}
```

Correct implementation (properly structured custom hook):
```javascript
// CORRECT
import { useState } from 'react';

export function useUserData() {
  const [user, setUser] = useState(null);
  // Custom hooks must start with "use" and live inside valid boundaries
  return { user, setUser };
}
```

Incorrect usage (conditional hook call):
```javascript
// INCORRECT
import { useEffect, useState } from 'react';

function Dashboard({ isAuthenticated }) {
  if (isAuthenticated) {
    // Violates the rules of hooks due to conditional execution
    const [data, setData] = useState([]);
  }
  
  return <div>Dashboard</div>;
}
```

Correct implementation (unconditional hook call):
```javascript
// CORRECT
import { useEffect, useState } from 'react';

function Dashboard({ isAuthenticated }) {
  const [data, setData] = useState([]);

  useEffect(() => {
    if (isAuthenticated) {
      // Conditions belong inside the hook, not around it
      fetchData().then(setData);
    }
  }, [isAuthenticated]);
  
  return <div>Dashboard</div>;
}
```

## Environment-Specific Notes

In local development, hot module replacement (HMR) can sometimes mask or exacerbate duplicate React package issues, especially in monorepos or when working with linked local packages (`npm link`). If you are running Docker containers for local development, ensure that your host machine's `node_modules` volume is not overriding or conflicting with the container's internal dependency resolution. Always verify that your build tool (such as Vite, Webpack, or Next.js) is configured to resolve a single, singleton instance of `react` and `react-dom`.

## Frequently Asked Questions

**Q: Can I call a hook inside a regular JavaScript loop or condition?**
A: **No.** React relies on the exact same order of hook calls on every single render pass. Placing hooks inside loops, conditions, or nested functions breaks this order and triggers the invalid hook call error.

**Q: Why does my custom hook throw this error even though it starts with "use"?**
A: **Ensure your custom hook actually calls other built-in React hooks and is being invoked inside a React function component.** A custom hook that contains no React hooks might not throw on its own, but calling built-in hooks from a non-component context will always fail.

**Q: How do I fix duplicate React versions in a monorepo?**
A: **Configure your package manager's workspace resolutions.** In npm or yarn, use the `resolutions` or `overrides` field in your root `package.json` to force all sub-dependencies to use a single, unified version of `react` and `react-dom`.

**Q: Can I use hooks inside a React class component?**
A: **No.** Hooks do not work inside class components. You must rewrite the class component as a functional component to use state and lifecycle hooks.

## Related Errors