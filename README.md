# Rehive SDK

A modern, fully typed TypeScript SDK for the Rehive platform and extension APIs. Tree-shakeable modular imports, shared authentication, and full autocomplete on every method.

> **Note:** This is version 4 of the Rehive JavaScript SDK -- a major rewrite with a modular architecture. For v3, see the [v3 branch](https://github.com/rehive/rehive-javascript/tree/v3). For v2, see the [v2 branch](https://github.com/rehive/rehive-javascript/tree/v2).

## Installation

```bash
npm install rehive
```

No build step? Use the [browser bundle](#browser-bundle-script-tag) instead -- a single `<script>` tag, no npm.

## Quick Start

### Modular API

Import only what you need. Each module is tree-shakeable and fully typed.

```typescript
import { createAuth } from "rehive/auth";
import { createUserApi } from "rehive/user";
import { createAdminApi } from "rehive/admin";
import { createConversionApi } from "rehive/extensions/conversion";

// Create a shared auth instance
const auth = createAuth({
  baseUrl: "https://api.rehive.com",
  storage: "local",           // "local" | "memory" | custom StorageAdapter
});

// Create API instances -- each uses auth.getToken() automatically
const user = createUserApi({ auth });
const admin = createAdminApi({ auth });
const conversion = createConversionApi({ auth });

// Authenticate
await auth.login({ user: "email@example.com", password: "pass", company: "myco" });

// All APIs are now authenticated -- full autocomplete on every method
await user.userRetrieve();
await admin.adminUsersList({});
await conversion.userConversionPairsList({});

// Logout
await auth.logout();
```

### Server-side with permanent token

```typescript
import { createAuth } from "rehive/auth";
import { createAdminApi } from "rehive/admin";

const auth = createAuth({ token: "your-permanent-admin-token" });
const admin = createAdminApi({ auth });

await admin.adminUsersCreate({ body: { email: "user@example.com" } });
```

### Authenticated Fetch (for custom endpoints)

For API endpoints not covered by the generated SDK, use `createAuthenticatedFetch` to get a `fetch` function that automatically injects the auth token:

```typescript
import { createAuth } from "rehive/auth";
import { createAuthenticatedFetch } from "rehive";

const auth = createAuth({ storage: "local" });
await auth.login({ user: "email@example.com", password: "pass", company: "myco" });

// Create an authenticated fetch -- handles token refresh automatically
const authFetch = createAuthenticatedFetch(auth);

// Use it like regular fetch, but with auth headers injected
const response = await authFetch("https://example.services.rehive.com/api/custom-endpoint/", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ data: { /* ... */ } }),
});
const data = await response.json();
```

## React Integration

For a complete working example, see the [interactive demo](./demo).

```typescript
import { AuthProvider, useAuth } from "rehive/react";

function App() {
  return (
    <AuthProvider config={{ baseUrl: "https://api.rehive.com", storage: "local" }}>
      <Dashboard />
    </AuthProvider>
  );
}

function Dashboard() {
  const { authUser, authLoading, login, logout, auth } = useAuth();

  if (authLoading) return <div>Loading...</div>;

  if (!authUser) {
    return (
      <button onClick={() => login({ user: "email@example.com", password: "pass", company: "myco" })}>
        Login
      </button>
    );
  }

  return (
    <div>
      <p>Logged in as {authUser.user.email}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

The `useAuth` hook provides: `authUser`, `authLoading`, `authError`, `login`, `register`, `registerCompany`, `logout`, `logoutAll`, `refresh`, `getSessions`, `switchToSession`, `clearAllSessions`, `deleteChallenge`, and `auth` (the `Auth` instance for creating modular API clients).

## Extension APIs

All 18 extension APIs follow the same pattern -- import the factory, pass `auth`, call methods:

```typescript
import { createConversionApi } from "rehive/extensions/conversion";
import { createRewardsApi } from "rehive/extensions/rewards";
import { createStellarApi } from "rehive/extensions/stellar";
import { createProductsApi } from "rehive/extensions/products";
import { createNotificationsApi } from "rehive/extensions/notifications";
import { createMassSendApi } from "rehive/extensions/mass-send";
import { createStellarTestnetApi } from "rehive/extensions/stellar-testnet";
import { createBusinessApi } from "rehive/extensions/business";
import { createPaymentRequestsApi } from "rehive/extensions/payment-requests";
import { createBridgeApi } from "rehive/extensions/bridge";
import { createAppApi } from "rehive/extensions/app";
import { createBillingApi } from "rehive/extensions/billing";
import { createBuilderApi } from "rehive/extensions/builder";
import { createRainApi } from "rehive/extensions/rain";
import { createAlchemyApi } from "rehive/extensions/alchemy";
import { createSumsubApi } from "rehive/extensions/sumsub";
import { createMukuruApi } from "rehive/extensions/mukuru";
import { createRiskReviewApi } from "rehive/extensions/risk-review";

const conversion = createConversionApi({ auth });
const rewards = createRewardsApi({ auth });
const stellar = createStellarApi({ auth });

// Each uses its default production base URL, or pass a custom one:
const conversionStaging = createConversionApi({
  auth,
  baseUrl: "https://staging-conversion.services.rehive.com/api/",
});
```

| Extension | Default Base URL |
|-----------|-----------------|
| Conversion | `https://conversion.services.rehive.com/api/` |
| Mass Send | `https://mass-send.services.rehive.com/api/` |
| Notifications | `https://notification.services.rehive.com/api/` |
| Products | `https://product.services.rehive.com/api/` |
| Rewards | `https://reward.services.rehive.com/api/` |
| Stellar | `https://stellar.services.rehive.com/api/` |
| Stellar Testnet | `https://stellar-testnet.services.rehive.com/api/` |
| Business | `https://business.services.rehive.com/api/` |
| Payment Requests | `https://payment-requests.services.rehive.com/api/` |
| Bridge | `https://bridge.services.rehive.com/api/` |
| App | `https://app.services.rehive.com/api/` |
| Billing | `https://billing.services.rehive.com/api/` |
| Builder | `https://builder.services.rehive.com/api/` |
| Rain | `https://rain.services.rehive.com/api/` |
| Alchemy | `https://alchemy.services.rehive.com/api/` |

## Browser bundle (script tag)

For plain HTML pages, CMS templates, prototypes and anywhere without a bundler, the SDK
ships a standalone build that exposes everything on a single `Rehive` global. No npm, no
module loader, no transpiler -- just a script tag.

```html
<script src="https://unpkg.com/rehive@5/dist/browser/rehive.min.js"></script>
<script>
  const auth = Rehive.createAuth({
    baseUrl: "https://api.rehive.com",
    storage: "local",
  });
  const user = Rehive.createUserApi({ auth });

  async function signIn() {
    await auth.login({ user: "email@example.com", password: "pass", company: "myco" });
    const me = await user.userRetrieve();
    console.log(me.data);
  }
</script>
```

Anything exported from the package root is on the global -- `Rehive.createAuth`,
`Rehive.createUserApi`, `Rehive.createAdminApi`, `Rehive.ApiError`,
`Rehive.createAuthenticatedFetch`, `Rehive.WebStorageAdapter` and friends. The names match
the ESM exports exactly, so the examples elsewhere in this README translate by prefixing
`Rehive.`.

### Which file

| File | Contains | Minified | Gzipped |
|------|----------|----------|---------|
| `dist/browser/rehive.min.js` | auth + user + admin | 149 KB | 22 KB |
| `dist/browser/rehive.full.min.js` | the above + all 17 extension clients | 485 KB | 50 KB |

`rehive.min.js` is what `unpkg.com/rehive` and `cdn.jsdelivr.net/npm/rehive` resolve to by
default. Reach for `rehive.full.min.js` only if you need extension APIs in the browser:

```html
<script src="https://unpkg.com/rehive@5/dist/browser/rehive.full.min.js"></script>
<script>
  const auth = Rehive.createAuth({ baseUrl: "https://api.rehive.com" });
  const conversion = Rehive.createConversionApi({ auth });
  const rewards = Rehive.createRewardsApi({ auth });
</script>
```

Both files define the same `Rehive` global, so load one or the other -- not both.
Unminified builds (`rehive.js`, `rehive.full.js`) sit alongside them for debugging, and the
minified files ship `.map` sourcemaps.

> **Pin your version.** `rehive@5` tracks the latest v5 release; use an exact version
> (`rehive@5.0.0`) if you need a byte-stable URL.

A runnable page lives at [`examples/browser.html`](./examples/browser.html) -- build the
bundles and open it to see a real unauthenticated API call go out.

### Using a bundler instead

If you have webpack/vite/rollup, keep using `import` -- the ESM build is tree-shakeable and
the browser bundle is not. Note the package deliberately sets no `browser` field, so
bundlers continue to resolve the modular entries rather than this global build.

## Error Handling

The SDK throws `ApiError` on non-200 responses:

```typescript
import { ApiError } from "rehive";

try {
  await user.userRetrieve();
} catch (error) {
  if (error instanceof ApiError) {
    console.log("Status:", error.status);    // 401, 400, 500, etc.
    console.log("Message:", error.message);  // Human-readable message
    console.log("Details:", error.error);    // Full API error response
  }
}
```

Subscribe to auth errors for global handling:

```typescript
const unsubscribe = auth.subscribeToErrors((error) => {
  if (error) {
    console.error("Auth error:", error.message);
  }
});
```

## Multi-Session Support

The auth module supports multiple concurrent sessions across different companies:

```typescript
// Login to multiple companies
await auth.login({ user: "user@example.com", password: "pass", company: "company-one" });
await auth.login({ user: "user@example.com", password: "pass", company: "company-two" });

// List and switch sessions
const sessions = auth.getSessions();                        // All sessions
const filtered = auth.getSessionsByCompany("company-one");  // By company
await auth.switchToSession("user-id", "company-two");       // Switch active

// Cleanup
await auth.clearAllSessions();  // Local only
await auth.logoutAll();         // Invalidates tokens on server
```

### Multiple tabs

Tabs on the same storage share the saved sessions. With `enableCrossTabSync` (the default) they also share the active session: a switch, logout or refresh in one tab is followed in the others, and every tab opens the stored one. With it off, each tab keeps its own active session, so one tab can stay on `company-one` while another uses `company-two`, and a reload reopens that tab's session (remembered in `sessionStorage`).

Refresh tokens are single-use, so a refresh runs under a [Web Lock](https://developer.mozilla.org/docs/Web/API/Web_Locks_API) per session: tabs refreshing the same session queue, and a tab that finds a newer, still valid copy of the session in storage takes those tokens instead of spending its own (an expired one is refreshed with its token). A refresh, a logout and `syncActiveSessionUser()` write back only their own session, under a second lock, so other tabs' logins and refreshes made meanwhile are kept. A failed refresh drops the session only if storage still holds the refresh token that failed, and a session logged out in another tab during a refresh ends with a `session-expired` event.

A tab waits at most 30 seconds for another tab's refresh of the same session. It then gives up and `getToken()` rejects with an `AbortError`, keeping the session; the tab holding the lock keeps it until its request ends.

### Failed refreshes

A session is dropped only when the platform turns its refresh token down (a 4xx answer: spent, expired or revoked). With no connection, a timeout, throttling or a server error, the session is kept: `refresh()` throws, `getToken()` throws instead of sending the request without a token, and `validateActiveSession()` returns `false` without expiring the session. The next call tries again.

## Storage Options

```typescript
import { createAuth } from "rehive/auth";
import { WebStorageAdapter, MemoryStorageAdapter, AsyncStorageAdapter } from "rehive";

// localStorage (default in browser, auto-detected)
const auth = createAuth({ storage: "local" });

// In-memory (not persisted -- good for tests)
const auth = createAuth({ storage: "memory" });

// Custom adapter (e.g. React Native AsyncStorage)
import AsyncStorage from "@react-native-async-storage/async-storage";
const auth = createAuth({ storage: new AsyncStorageAdapter(AsyncStorage) });

// Or implement your own StorageAdapter
const auth = createAuth({
  storage: {
    getItem: async (key) => { /* ... */ },
    setItem: async (key, value) => { /* ... */ },
    removeItem: async (key) => { /* ... */ },
  },
});
```

## Auth Configuration

```typescript
import { createAuth, type AuthConfig } from "rehive/auth";

const auth = createAuth({
  baseUrl: "https://api.rehive.com",    // API base URL (default: https://api.rehive.com)
  storage: "local",                     // Storage adapter or shorthand
  token: "permanent-token",             // Server-side permanent token
  enableCrossTabSync: true,             // Sync auth across browser tabs (default: true)
  refreshTokenDuration: 86400,          // Refresh token lifespan in seconds (default: company setting)
});
```

## Session Duration

By default, the SDK requests a 900-second (15-minute) session duration on login and register. You can customize this or disable it entirely for companies with custom session durations disabled (`allow_session_durations: false`):

```typescript
// Use a custom session duration (in seconds)
await auth.login({ user: "user@example.com", password: "pass", company: "myco", session_duration: 3600 });

// Opt out of custom session duration (for companies with allow_session_durations disabled)
await auth.login({ user: "user@example.com", password: "pass", company: "myco", session_duration: null });

// Use the default (900 seconds)
await auth.login({ user: "user@example.com", password: "pass", company: "myco" });
```

The same `session_duration` option is available on `auth.register()`.

## Refresh Token Duration

A refresh token keeps a session alive: each refresh issues a new one, so a user stays signed in as long as they come back before it expires. Set its lifespan once with `refreshTokenDuration`; without it, the company's `default_refresh_token_duration` applies (31 days unless changed).

```typescript
const auth = createAuth({ refreshTokenDuration: 86400 }); // 24 hours

// Override per call, or send none (for companies with allow_session_durations disabled)
await auth.login({ user: "user@example.com", password: "pass", company: "myco", refresh_token_duration: 3600 });
await auth.login({ user: "user@example.com", password: "pass", company: "myco", session_duration: null, refresh_token_duration: null });
```

- The SDK never asks for a refresh token shorter than the session duration it sends; the platform rejects that.
- With `session_duration: null` (the company's session length), the configured lifespan is not sent on login; the session adopts it on its first refresh instead.
- A refresh sends an empty body, and the platform reuses the durations the session was created with.
- A session saved without a lifespan (an older SDK version, `registerCompany`, `importToken`, a `session_duration: null` login) refreshes as older versions did, sending its `session_duration`, plus `refreshTokenDuration` if set. Once the lifespan is saved, later refreshes send an empty body. If the platform rejects either duration, the SDK refreshes again with an empty body.

## Architecture

```
rehive/
├── rehive/auth           → createAuth()
├── rehive/user           → createUserApi()
├── rehive/admin          → createAdminApi()
├── rehive/extensions/*   → create*Api() for each extension
├── rehive/react          → AuthProvider, useAuth
└── rehive                → re-exports + utilities
```

Each module is a separate entry point with its own bundle. Import only the factories you need for optimal tree-shaking.

### How it works

1. `createAuth()` manages sessions, tokens, and refresh internally using its own openapi-ts client
2. Each API factory (`createUserApi`, `createAdminApi`, etc.) creates an openapi-ts client configured with `auth: () => auth.getToken()`
3. `bindSdk()` injects the client into every generated SDK function, preserving full type safety
4. All methods use v4 structured parameters: `{ query, body, path }`

## Available APIs

| API | Import | Methods |
|-----|--------|---------|
| Platform User | `rehive/user` | 214 |
| Platform Admin | `rehive/admin` | 437 |
| Conversion | `rehive/extensions/conversion` | 60 |
| Mass Send | `rehive/extensions/mass-send` | 24 |
| Notifications | `rehive/extensions/notifications` | 41 |
| Products | `rehive/extensions/products` | 241 |
| Rewards | `rehive/extensions/rewards` | 30 |
| Stellar | `rehive/extensions/stellar` | 101 |
| Stellar Testnet | `rehive/extensions/stellar-testnet` | 101 |
| Business | `rehive/extensions/business` | 84 |
| Payment Requests | `rehive/extensions/payment-requests` | 77 |
| Bridge | `rehive/extensions/bridge` | 64 |
| App | `rehive/extensions/app` | 48 |
| Billing | `rehive/extensions/billing` | 13 |
| Builder | `rehive/extensions/builder` | 18 |
| Rain | `rehive/extensions/rain` | 27 |
| Alchemy | `rehive/extensions/alchemy` | 32 |
| Sumsub | `rehive/extensions/sumsub` | 26 |
| Mukuru | `rehive/extensions/mukuru` | 24 |
| Risk Review | `rehive/extensions/risk-review` | 18 |

**Total: 1,680 typed API methods across platform and extensions**

## Development

```bash
# Build (module entries + the browser bundles)
npm run build

# Build only the standalone browser bundles
npm run build:browser

# Type check
npm run typecheck

# Run tests
npm test

# Regenerate API clients from OpenAPI specs
npm run codegen:openapi-ts
```

See [CODEGEN.md](./CODEGEN.md) for the full code generation workflow.

## License

MIT License
