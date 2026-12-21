# React

Check the installed React version, compiler, hook lint rules, server rendering and data or state libraries. Skip enforced lint findings. Inspect suppressions. Judge APIs and memoization against the installed setup.

Walk each changed component or hook through mount, an update, unmount and the development remount under Strict Mode. Track state by position and key, effect setup and cleanup, and which children and consumers render.

- **Render purity.** Look for mutations of shared inputs, ref access during render, side effects and nondeterministic output.
- **Identity.** Trace a reorder, refresh or entity switch. Watch unstable keys, nested component definitions, conditional wrappers that destroy a subtree, and reused state that belongs to the previous entity.
- **State.** Check derived or mirrored values, contradictory flags and a second copy of cached server data. Identify which copy can go stale.
- **Effects.** Check subscriptions, dependencies and cleanup. Look for actions replayed on mount, cascading effects, derived state updates, stale closures and external stores read without a consistent snapshot.
- **Async work.** Reverse the order of two responses. Check cancellation, stale writes, request waterfalls, promises recreated in render and loading or error boundaries that hide unrelated UI.
- **Render cost.** Trace changing object or function identity through memoized children and context. Flag fan-out only where it reaches expensive work or a large subtree.
- **Server and client.** Check hydration differences, client boundaries pulling server code or secrets into the bundle, validation and authorization on server functions, unsafe HTML and untrusted URLs.

Name the transition and visible consequence. Prefer an existing pattern that fixes the cause.
