# Next.js Module not found: Can't resolve 'X'
> Encountering "Module not found: Can't resolve 'X'" means Next.js cannot locate an imported module during build or runtime; this guide explains how to identify and fix it efficiently.

## What This Error Means

When you see the error "Next.js Module not found: Can't resolve 'X'", it indicates that the Next.js build process, powered by Webpack or SWC, was unable to locate a file or package that you're attempting to import. The `'X'` in the error message represents the specific path or module name that couldn't be resolved. This issue typically prevents your application from compiling or running, affecting both development (`npm run dev`) and production builds (`npm run build`). Fundamentally, it's a file system or module resolution problem: the bundler is looking for something at a certain location, but it isn't there, or the path specified is incorrect.

## Why It Happens

This error arises when the module resolution mechanism within Next.js fails to map an `import` statement to an actual file on disk or an installed `node_modules` package. Several underlying factors can contribute to this:

*   **Incorrect Path Specification:** The most common reason is simply a typo or an incorrect relative path in your import statement.
*   **Missing Package:** The module you're trying to import might be a third-party package that hasn't been installed yet, or its installation is corrupted.
*   **Configuration Mismatch:** Project-level configurations like `tsconfig.json` (for TypeScript) or `jsconfig.json` (for JavaScript) define how paths and aliases are resolved. If these are incorrect, module resolution will fail.
*   **Case Sensitivity Issues:** While local development on macOS or Windows might be forgiving with file/folder casing, build environments (especially Linux-based CI/CD pipelines or Docker containers) are strictly case-sensitive. `components/Button.tsx` is different from `components/button.tsx`. I've seen this lead to frustrating "works on my machine, fails in CI" scenarios.
*   **Caching Problems:** Stale build caches (`.next` folder) or `node_modules` caches can sometimes lead to incorrect resolution, especially after refactoring or dependency updates.
*   **Monorepo Complexities:** In monorepo setups, package hoisting, workspace configurations, or incorrect `tsconfig.json` project references can complicate module resolution.
*   **Transpilation Requirements:** Sometimes, a specific module might require custom transpilation rules (e.g., an ESM module in a CJS context, or a package using experimental syntax) that Next.js's default setup doesn't handle, leading to resolution failures.

## Common Causes

Let's break down the most frequent scenarios that trigger this "Module not found" error:

1.  **Typo or Incorrect Relative Path:** This is the low-hanging fruit.
    *   You might type `import { Button } from './componets/Button'` instead of `components`.
    *   Or `import { Layout } from './Layout'` when `Layout.tsx` is actually in `../Layout`.
    *   Forgetting the file extension (e.g., `import styles from './styles'` instead of `'./styles.module.css'`) can also be a cause, though Next.js often handles common extensions like `.js`, `.jsx`, `.ts`, `.tsx`, `.json` implicitly.

2.  **Missing `node_modules` or Uninstalled Package:**
    *   You cloned a repository and forgot to run `npm install` (or `yarn install`, `pnpm install`).
    *   A new dependency was added, but your `node_modules` isn't up-to-date.
    *   The `node_modules` directory became corrupted, or packages weren't installed correctly.

3.  **Case Sensitivity Mismatch:**
    *   Your file is `MyComponent.tsx` but you import `myComponent.tsx`. On Windows or macOS (default settings), this often works. On Linux (most CI/CD, Vercel, Docker), it will fail. *This is a classic pitfall that often only surfaces in production environments.*

4.  **Misconfigured Path Aliases (`tsconfig.json` / `jsconfig.json`):**
    *   You're using path aliases like `@components/Button` but your `tsconfig.json` or `jsconfig.json` file doesn't have the `paths` property correctly configured, or the `baseUrl` is wrong.
    *   The alias definition might exist, but the target path it maps to is incorrect.

5.  **External Package Export Issues:**
    *   Sometimes, the module `'X'` itself might not be exporting what you're trying to import. For example, trying to `import { default as X }` when the package only has named exports, or vice-versa. While less common for the exact "Can't resolve 'X'" error, it can manifest similarly if the bundler can't find the *entry point* of the module.

6.  **Next.js Cache Invalidation:**
    *   After significant refactoring, dependency updates, or `tsconfig.json` changes, the `.next` build cache might hold onto stale information, leading to resolution errors even after the underlying fix.

## Step-by-Step Fix

Here's a systematic approach to troubleshoot and resolve "Module not found: Can't resolve 'X'":

1.  **Examine the Error Message Closely:**
    *   Look at the full error output. What exactly is `'X'`? Is it `components/Button` (a local path), `lodash` (a node module), or `@utils/helpers` (an alias)? The type of `'X'` will guide your initial investigation.
    *   Does the error provide a line number or file where the import is happening? Navigate directly to that file.

2.  **Verify the Import Path/Module Name:**
    *   **Local Paths:** If `'X'` is a relative path (e.g., `./components/Button` or `../types/User`), navigate to the importing file and manually trace the path. Does `components/Button` actually exist relative to the importing file? Is the file name correct, including its extension (e.g., `Button.tsx`, `index.ts`)?
    *   **Node Modules:** If `'X'` is a package name (e.g., `axios`, `react-query`), check your `package.json` to ensure it's listed under `dependencies` or `devDependencies`.
    *   **Typo Check:** Seriously, double-check every character. One missing letter or an extra space can cause this.

3.  **Reinstall Dependencies and Clear `node_modules`:**
    *   If `'X'` is a `node_modules` package, or you suspect general dependency corruption, a clean reinstall is often effective.
    *   First, try simply running your package manager's install command:
        ```bash
        npm install
        # or
        yarn install
        # or
        pnpm install
        ```
    *   If that doesn't work, perform a more thorough cleanup:
        ```bash
        rm -rf node_modules package-lock.json yarn.lock .next && npm install
        # Or if using Yarn
        # rm -rf node_modules yarn.lock .next && yarn install
        ```
        This removes existing installations and forces a fresh install, alongside clearing the Next.js cache.

4.  **Inspect `tsconfig.json` or `jsconfig.json` (for Path Aliases):**
    *   If you're using path aliases (e.g., `@components`, `@utils`), open your `tsconfig.json` (TypeScript) or `jsconfig.json` (JavaScript).
    *   Ensure that `compilerOptions.baseUrl` is set correctly (often `.` for the project root).
    *   Verify that the `compilerOptions.paths` property maps your alias (e.g., `@components/*`) to the correct physical directory (e.g., `["src/components/*"]`).
    *   Example:
        ```json
        // tsconfig.json
        {
          "compilerOptions": {
            "baseUrl": ".", // Important!
            "paths": {
              "@components/*": ["src/components/*"],
              "@utils/*": ["src/utils/*"]
            }
          }
        }
        ```
    *   Next.js also supports direct aliases in `next.config.js` via Webpack configuration, but the `tsconfig.json`/`jsconfig.json` method is generally preferred for clarity and IDE support.

5.  **Clear Next.js Cache and Restart Development Server:**
    *   Next.js caches build artifacts in the `.next` folder. Stale caches can cause issues, especially after dependency updates or path changes.
    *   Delete the `.next` directory: `rm -rf .next`
    *   Then, restart your development server: `npm run dev`
    *   I've personally found this step crucial after significant refactoring, as it forces Next.js to re-evaluate all modules from scratch.

6.  **Check for Case Sensitivity Mismatches:**
    *   This is particularly important if your development environment (e.g., Windows, default macOS) is case-insensitive, but your build environment (e.g., Linux, Vercel) is case-sensitive.
    *   Ensure that the file name in your `import` statement (`MyComponent.tsx`) exactly matches the actual file name on disk (`MyComponent.tsx`, not `myComponent.tsx`). Do this for all directories in the path as well.
    *   You can use `ls -F <directory>` or your IDE's file explorer to verify actual casing.

7.  **Consider `next.config.js` for Transpilation (Advanced):**
    *   If you're trying to import a package from `node_modules` that requires specific transpilation (e.g., it's written in ESM and your project is CJS, or uses newer JS features not covered by default), you might need `next-transpile-modules` or a similar solution.
    *   This usually manifests as an error inside a `node_modules` file, not directly "Can't resolve 'X'", but it's worth noting if resolution issues persist with external packages.
    *   Example using `next-transpile-modules` (if necessary):
        ```javascript
        // next.config.js
        const withTM = require('next-transpile-modules')(['some-untranspiled-package']);

        module.exports = withTM({
          // your other Next.js config
        });
        ```

8.  **Monorepo-Specific Checks:**
    *   If you're in a monorepo, verify that internal packages are correctly linked or hoisted.
    *   Ensure your workspace configuration (e.g., in `package.json` for Yarn/pnpm workspaces) correctly includes all relevant packages.
    *   For TypeScript monorepos, check if `tsconfig.json` `references` are correctly configured if you're using project references.

## Code Examples

Here are some concise examples demonstrating common fixes:

**1. Correcting a Relative Import Path:**

If your `components/Button/Button.tsx` file tries to import `styles.module.css` from the same folder:

```javascript
// src/components/Button/Button.tsx
// Incorrect (looking two levels up for 'styles')
// import styles from '../../styles.module.css';

// Correct (looking in the same directory)
import styles from './styles.module.css';
```

**2. Fixing Path Aliases with `tsconfig.json`:**

Assuming your source code is in `src/`, and you want to use `@components` for `src/components`:

```json
// tsconfig.json (or jsconfig.json)
{
  "compilerOptions": {
    "baseUrl": ".", // Very important!
    "paths": {
      "@components/*": ["src/components/*"],
      "@utils/*": ["src/utils/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"]
}
```

Then, import using the alias:

```javascript
// src/pages/index.tsx
import { Button } from '@components/Button/Button'; // Assuming Button.tsx is in src/components/Button/
import { formatDate } from '@utils/date'; // Assuming date.ts is in src/utils/
```

**3. Comprehensive Cache Clearing and Reinstallation:**

```bash
# For npm users:
rm -rf node_modules .next package-lock.json && npm install && npm run dev

# For Yarn users:
rm -rf node_modules .next yarn.lock && yarn install && yarn dev

# For pnpm users:
rm -rf node_modules .next pnpm-lock.yaml && pnpm install && pnpm dev
```

## Environment-Specific Notes

The "Module not found" error can behave differently or have specific root causes depending on your development and deployment environment.

*   **Local Development (Windows/macOS):**
    *   Often the least strict, especially regarding file path case sensitivity. You might have `mycomponent.tsx` imported as `MyComponent.tsx` and it works fine on your machine.
    *   `node_modules` corruption or simple typos are the most frequent causes here.
    *   Quick iterations mean clearing `.next` and `node_modules` is usually fast to test.

*   **Docker Containers:**
    *   **Case Sensitivity:** Docker containers run on Linux, so any case sensitivity mismatches that worked locally on Windows/macOS will break the build inside Docker. This is a very common source of frustration.
    *   **`node_modules` Caching/Copying:** Ensure your `Dockerfile` correctly copies your `package.json` and `yarn.lock`/`package-lock.json`, and then runs `npm install` *before* copying the rest of your application code. If `node_modules` is copied from the host or is a volume mount, permission issues or OS differences can arise.
    *   **Build Context:** The Docker build context might not include all necessary files if you're not careful with your `.dockerignore`.
    *   *I've spent countless hours debugging this in production environments where the build would pass, but the runtime failed due to subtly mismatched `node_modules` in the image.*

*   **Cloud Deployment (Vercel, AWS Amplify, Netlify, etc.):**
    *   **Linux Build Environment:** Like Docker, these platforms use Linux-based build environments, making case sensitivity a critical factor. Double-check all file and folder names.
    *   **Dependency Installation:** Verify the build logs from your cloud provider. Did `npm install` complete successfully? Were there any warnings or errors during the dependency installation step? Sometimes a package might fail to install due to a missing build tool on the cloud's build image.
    *   **Build Cache:** Many platforms offer options to clear the build cache. If you suspect stale dependencies or `.next` artifacts, try triggering a deploy with a cleared cache.
    *   **Environment Variables:** Ensure any environment variables crucial for module resolution (e.g., related to specific package versions or build flags) are correctly configured in your cloud environment.
    *   **Production Dependencies:** Make sure all packages required at runtime are in `dependencies` in `package.json`, not `devDependencies`. Production builds often strip `devDependencies`.

## Frequently Asked Questions

**Q: Why does it work locally but fail on my CI/CD pipeline or in Docker?**
**A:** This is almost always a case sensitivity issue. Your local development environment (especially Windows or default macOS) is forgiving, but Linux-based CI/CD runners and Docker containers are not. `components/Button.tsx` is not the same as `Components/Button.tsx` on Linux. Other reasons include `node_modules` not being correctly installed or cached in the build environment, or subtle differences in Node.js versions.

**Q: I've tried reinstalling `node_modules` and deleting `.next`, but it still fails. What next?**
**A:** Go back to basics: meticulously verify the *exact* module name and path in the error message. Does the file or package *actually* exist at that location with that precise casing? If it's an alias, re-read your `tsconfig.json`/`jsconfig.json` very carefully. Try a direct, non-aliased import of the file to rule out alias issues. Sometimes, a full system restart can help clear any lingering file handle issues, though this is rare.

**Q: Can this be related to monorepos?**
**A:** Yes, absolutely. Monorepos introduce complexities with package hoisting, workspace configurations, and cross-package dependencies. Ensure your `package.json` workspaces, `nohoist` settings (if using Yarn), and `tsconfig.json` project references are correctly configured and in sync across packages. The module might be missing from the root `node_modules` due to incorrect hoisting, or a local package isn't correctly built/linked.

**Q: What if the module is dynamically imported using `import()`?**
**A:** Dynamic imports still need to resolve to a valid path. The issue would likely be with the string literal or variable passed to `import()`. Ensure it forms a correct, resolvable path. For example, `import('../components/MyComponent')` needs `MyComponent` to exist at that path. If the path is constructed dynamically (e.g., `import(\`../components/${componentName}\`)`), double-check the value of `componentName`.

**Q: Does the Next.js version matter for this error?**
**A:** While the core module resolution mechanism remains stable across Next.js versions, updates (especially major ones) can sometimes change underlying Webpack/SWC configurations or introduce new behaviors that might subtly affect how certain types of modules are resolved, particularly for advanced features like Server Components or Edge Runtimes. Always consult the official Next.js upgrade guides and release notes if you encounter this error right after an upgrade.

## Related Errors