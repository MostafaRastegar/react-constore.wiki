<html><head></head><body><h1>📦 Installation &amp; Setup</h1>
<p>Getting started with React ConStore is incredibly simple. This guide will walk you through installation and basic setup for different environments.</p>
<h2>🚀 Quick Installation</h2>
<h3>NPM</h3>
<pre><code class="language-bash">npm install react-constore
</code></pre>
<h3>Yarn</h3>
<pre><code class="language-bash">yarn add react-constore
</code></pre>
<h3>PNPM</h3>
<pre><code class="language-bash">pnpm add react-constore
</code></pre>
<h3>CDN (Browser)</h3>
<pre><code class="language-html">&lt;script src="https://unpkg.com/react-constore@latest/dist/react-constore.min.js"&gt;&lt;/script&gt;
</code></pre>
<h2>✅ Requirements</h2>

Requirement | Version | Why?
-- | -- | --
React | 18.0+ | Uses concurrent features & automatic batching
TypeScript | 4.5+ (optional) | Full type safety support
Node.js | 16+ | For development environment


<h2>🎯 Environment Setup</h2>
<h3>1. Standard React App</h3>
<pre><code class="language-jsx">// src/store.js
import createStore from 'react-constore';

export const store = createStore({
  count: 0,
  user: { name: 'Guest' },
  theme: 'light'
});

// src/App.js
import React from 'react';
import { store } from './store';

function App() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    &lt;div&gt;
      &lt;h1&gt;Count: {count}&lt;/h1&gt;
      &lt;button onClick={() =&gt; setCount(count + 1)}&gt;
        Increment
      &lt;/button&gt;
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h3>2. Next.js App Router (13+)</h3>
<pre><code class="language-jsx">// app/lib/store.js
'use client'; // ⚠️ Required for client-side state
import createStore from 'react-constore';

export const store = createStore({
  user: null,
  cart: [],
  theme: 'light'
});

// app/components/Counter.jsx
'use client';
import { store } from '../lib/store';

export function Counter() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    &lt;div&gt;
      &lt;p&gt;Count: {count}&lt;/p&gt;
      &lt;button onClick={() =&gt; setCount(c =&gt; c + 1)}&gt;+1&lt;/button&gt;
    &lt;/div&gt;
  );
}

// app/page.js (Server Component)
import { Counter } from './components/Counter';

export default function HomePage() {
  return (
    &lt;div&gt;
      &lt;h1&gt;My Next.js App&lt;/h1&gt;
      &lt;Counter /&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<h3>3. Next.js Pages Router</h3>
<pre><code class="language-jsx">// lib/store.js
import createStore from 'react-constore';

export const store = createStore({
  user: null,
  posts: []
});

// pages/_app.js
import { store } from '../lib/store';

function MyApp({ Component, pageProps }) {
  return &lt;Component {...pageProps} /&gt;;
}

export default MyApp;

// pages/index.js
import { store } from '../lib/store';

export default function HomePage() {
  const [user, setUser] = store.useStoreKey('user');
  
  return (
    &lt;div&gt;
      &lt;h1&gt;Welcome {user?.name || 'Guest'}&lt;/h1&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<h3>4. Vite + React</h3>
<pre><code class="language-jsx">// src/store/index.js
import createStore from 'react-constore';

export const appStore = createStore({
  isLoading: false,
  data: null,
  error: null
});

// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  &lt;React.StrictMode&gt;
    &lt;App /&gt;
  &lt;/React.StrictMode&gt;
);

// src/App.jsx
import { appStore } from './store';

function App() {
  const [isLoading] = appStore.useStoreKey('isLoading');
  
  return (
    &lt;div className="App"&gt;
      {isLoading ? 'Loading...' : 'Ready!'}
    &lt;/div&gt;
  );
}

export default App;
</code></pre>
<h2>🔧 TypeScript Setup</h2>
<h3>Basic TypeScript Configuration</h3>
<pre><code class="language-typescript">// store/types.ts
export interface User {
  id: string;
  name: string;
  email: string;
  avatar?: string;
}

export interface AppState {
  // User data
  user: User | null;
  isAuthenticated: boolean;
  
  // UI state
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  
  // App data
  posts: Post[];
  loading: boolean;
  error: string | null;
}

// store/index.ts
import createStore from 'react-constore';
import type { AppState } from './types';

export const store = createStore&lt;AppState&gt;({
  // User data
  user: null,
  isAuthenticated: false,
  
  // UI state
  theme: 'light',
  sidebarOpen: false,
  
  // App data
  posts: [],
  loading: false,
  error: null
});

// Now you get full type safety! 🎉
</code></pre>
<h3>Advanced TypeScript Usage</h3>
<pre><code class="language-typescript">// store/store.ts
import createStore from 'react-constore';

interface Product {
  id: string;
  name: string;
  price: number;
}

interface ShoppingState {
  products: Product[];
  cart: { productId: string; quantity: number }[];
  total: number;
}

export const shoppingStore = createStore&lt;ShoppingState&gt;({
  products: [],
  cart: [],
  total: 0
});

// Type-safe usage in components
function ProductList() {
  // TypeScript knows products is Product[]
  const [products, setProducts] = shoppingStore.useStoreKey('products');
  
  // TypeScript will catch type errors
  const addProduct = (product: Product) =&gt; {
    setProducts([...products, product]);
  };
  
  return (
    &lt;div&gt;
      {products.map(product =&gt; (
        &lt;div key={product.id}&gt;
          {product.name} - ${product.price}
        &lt;/div&gt;
      ))}
    &lt;/div&gt;
  );
}
</code></pre>
<h2>🛠️ Development Tools</h2>
<h3>1. Browser DevTools Extension</h3>
<pre><code class="language-jsx">// Enable debugging (development only)
const store = createStore({
  count: 0,
  user: null
});

// Add debug logging
if (process.env.NODE_ENV === 'development') {
  store.subscribe((state) =&gt; {
    console.log('🔄 State updated:', state);
  });
}
</code></pre>
<h3>2. Custom Logger Middleware</h3>
<pre><code class="language-jsx">// utils/logger.js
export function createStoreWithLogger(initialState) {
  const store = createStore(initialState);
  const originalSetState = store.setState;
  
  store.setState = (update) =&gt; {
    const prevState = store.getState();
    originalSetState(update);
    const nextState = store.getState();
    
    if (process.env.NODE_ENV === 'development') {
      console.group('🔄 State Update');
      console.log('Previous:', prevState);
      console.log('Update:', update);
      console.log('Next:', nextState);
      console.groupEnd();
    }
  };
  
  return store;
}

// store/index.js
import { createStoreWithLogger } from '../utils/logger';

export const store = createStoreWithLogger({
  count: 0,
  user: null
});
</code></pre>
<h2>🧪 Testing Setup</h2>
<h3>Jest Configuration</h3>
<pre><code class="language-javascript">// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['&lt;rootDir&gt;/src/setupTests.js'],
  moduleNameMapping: {
    '^@/(.*)$': '&lt;rootDir&gt;/src/$1'
  }
};

// src/setupTests.js
import '@testing-library/jest-dom';
</code></pre>
<h3>Basic Test Example</h3>
<pre><code class="language-javascript">// __tests__/store.test.js
import { renderHook, act } from '@testing-library/react';
import createStore from 'react-constore';

describe('Store Setup', () =&gt; {
  it('should initialize with correct values', () =&gt; {
    const store = createStore({
      count: 0,
      user: { name: 'Guest' }
    });
    
    expect(store.getState('count')).toBe(0);
    expect(store.getState('user')).toEqual({ name: 'Guest' });
  });
  
  it('should work with hooks', () =&gt; {
    const store = createStore({ count: 0 });
    
    const { result } = renderHook(() =&gt; store.useStoreKey('count'));
    
    act(() =&gt; {
      result.current[1](5); // setCount(5)
    });
    
    expect(result.current[0]).toBe(5);
  });
});
</code></pre>
<h2>🔍 Verification</h2>
<p>After setup, verify everything works correctly:</p>
<pre><code class="language-jsx">// components/SetupTest.jsx
import { store } from '../store';

function SetupTest() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    &lt;div style={{ padding: '20px', border: '1px solid #ccc' }}&gt;
      &lt;h3&gt;Setup Verification&lt;/h3&gt;
      &lt;p&gt;Count: {count}&lt;/p&gt;
      &lt;button onClick={() =&gt; setCount(count + 1)}&gt;
        Increment
      &lt;/button&gt;
      &lt;p&gt;
        {count &gt; 0 ? '✅ React ConStore is working!' : '⏳ Click to test...'}
      &lt;/p&gt;
    &lt;/div&gt;
  );
}

export default SetupTest;
</code></pre>
<h2>🚨 Common Setup Issues</h2>
<h3>Issue 1: "Cannot read properties of undefined"</h3>
<pre><code class="language-jsx">// ❌ Wrong - Missing 'use client' in Next.js
import createStore from 'react-constore';

// ✅ Correct - Add 'use client' directive
'use client';
import createStore from 'react-constore';
</code></pre>
<h3>Issue 2: SSR Hydration Mismatch</h3>
<pre><code class="language-jsx">// ❌ Wrong - Server/client state mismatch
const store = createStore({
  timestamp: Date.now() // Different on server vs client!
});

// ✅ Correct - Consistent initial state
const store = createStore({
  timestamp: 0 // Same on server and client
});

// Set dynamic values after hydration
useEffect(() =&gt; {
  store.setState({ timestamp: Date.now() });
}, []);
</code></pre>
<h3>Issue 3: TypeScript Errors</h3>
<pre><code class="language-typescript">// ❌ Wrong - No type definition
const store = createStore({ count: 0 });
const [user] = store.useStoreKey('user'); // TS Error!

// ✅ Correct - Define complete interface
interface AppState {
  count: number;
  user?: { name: string };
}

const store = createStore&lt;AppState&gt;({ count: 0 });
</code></pre>
<h2>🎯 Next Steps</h2>
<p>Now that you have React ConStore installed and configured:</p>
<ol>
<li><strong>📖 Read the <a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a></strong> - Build your first app</li>
<li><strong>🎣 Learn the <a href="https://claude.ai/chat/useStoreKey-Hook">useStoreKey() Hook</a></strong> - Most commonly used hook</li>
<li><strong>🔧 Explore <a href="https://claude.ai/chat/Core-Concepts">Core Concepts</a></strong> - Understand the fundamentals</li>
</ol>
<hr>
<p><strong>Need help?</strong> Check our <a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a> guide or <a href="https://github.com/mostafarastegar/react-constore/issues">open an issue</a>.</p>
<p>← <a href="https://claude.ai/chat/Home">Back to Home</a> | <a href="https://claude.ai/chat/Quick-Start-Guide">Next: Quick Start Guide</a> →</p></body></html># 📦 Installation & Setup

Getting started with React ConStore is incredibly simple. This guide will walk you through installation and basic setup for different environments.

## 🚀 Quick Installation

### NPM
```bash
npm install react-constore
```

### Yarn
```bash
yarn add react-constore
```

### PNPM
```bash
pnpm add react-constore
```

### CDN (Browser)
```html
<script src="https://unpkg.com/react-constore@latest/dist/react-constore.min.js"></script>
```

## ✅ Requirements

| Requirement | Version | Why? |
|------------|---------|------|
| **React** | 18.0+ | Uses concurrent features & automatic batching |
| **TypeScript** | 4.5+ *(optional)* | Full type safety support |
| **Node.js** | 16+ | For development environment |

## 🎯 Environment Setup

### 1. Standard React App

```jsx
// src/store.js
import createStore from 'react-constore';

export const store = createStore({
  count: 0,
  user: { name: 'Guest' },
  theme: 'light'
});

// src/App.js
import React from 'react';
import { store } from './store';

function App() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

export default App;
```

### 2. Next.js App Router (13+)

```jsx
// app/lib/store.js
'use client'; // ⚠️ Required for client-side state
import createStore from 'react-constore';

export const store = createStore({
  user: null,
  cart: [],
  theme: 'light'
});

// app/components/Counter.jsx
'use client';
import { store } from '../lib/store';

export function Counter() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}

// app/page.js (Server Component)
import { Counter } from './components/Counter';

export default function HomePage() {
  return (
    <div>
      <h1>My Next.js App</h1>
      <Counter />
    </div>
  );
}
```

### 3. Next.js Pages Router

```jsx
// lib/store.js
import createStore from 'react-constore';

export const store = createStore({
  user: null,
  posts: []
});

// pages/_app.js
import { store } from '../lib/store';

function MyApp({ Component, pageProps }) {
  return <Component {...pageProps} />;
}

export default MyApp;

// pages/index.js
import { store } from '../lib/store';

export default function HomePage() {
  const [user, setUser] = store.useStoreKey('user');
  
  return (
    <div>
      <h1>Welcome {user?.name || 'Guest'}</h1>
    </div>
  );
}
```

### 4. Vite + React

```jsx
// src/store/index.js
import createStore from 'react-constore';

export const appStore = createStore({
  isLoading: false,
  data: null,
  error: null
});

// src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

// src/App.jsx
import { appStore } from './store';

function App() {
  const [isLoading] = appStore.useStoreKey('isLoading');
  
  return (
    <div className="App">
      {isLoading ? 'Loading...' : 'Ready!'}
    </div>
  );
}

export default App;
```

## 🔧 TypeScript Setup

### Basic TypeScript Configuration

```typescript
// store/types.ts
export interface User {
  id: string;
  name: string;
  email: string;
  avatar?: string;
}

export interface AppState {
  // User data
  user: User | null;
  isAuthenticated: boolean;
  
  // UI state
  theme: 'light' | 'dark';
  sidebarOpen: boolean;
  
  // App data
  posts: Post[];
  loading: boolean;
  error: string | null;
}

// store/index.ts
import createStore from 'react-constore';
import type { AppState } from './types';

export const store = createStore<AppState>({
  // User data
  user: null,
  isAuthenticated: false,
  
  // UI state
  theme: 'light',
  sidebarOpen: false,
  
  // App data
  posts: [],
  loading: false,
  error: null
});

// Now you get full type safety! 🎉
```

### Advanced TypeScript Usage

```typescript
// store/store.ts
import createStore from 'react-constore';

interface Product {
  id: string;
  name: string;
  price: number;
}

interface ShoppingState {
  products: Product[];
  cart: { productId: string; quantity: number }[];
  total: number;
}

export const shoppingStore = createStore<ShoppingState>({
  products: [],
  cart: [],
  total: 0
});

// Type-safe usage in components
function ProductList() {
  // TypeScript knows products is Product[]
  const [products, setProducts] = shoppingStore.useStoreKey('products');
  
  // TypeScript will catch type errors
  const addProduct = (product: Product) => {
    setProducts([...products, product]);
  };
  
  return (
    <div>
      {products.map(product => (
        <div key={product.id}>
          {product.name} - ${product.price}
        </div>
      ))}
    </div>
  );
}
```

## 🛠️ Development Tools

### 1. Browser DevTools Extension

```jsx
// Enable debugging (development only)
const store = createStore({
  count: 0,
  user: null
});

// Add debug logging
if (process.env.NODE_ENV === 'development') {
  store.subscribe((state) => {
    console.log('🔄 State updated:', state);
  });
}
```

### 2. Custom Logger Middleware

```jsx
// utils/logger.js
export function createStoreWithLogger(initialState) {
  const store = createStore(initialState);
  const originalSetState = store.setState;
  
  store.setState = (update) => {
    const prevState = store.getState();
    originalSetState(update);
    const nextState = store.getState();
    
    if (process.env.NODE_ENV === 'development') {
      console.group('🔄 State Update');
      console.log('Previous:', prevState);
      console.log('Update:', update);
      console.log('Next:', nextState);
      console.groupEnd();
    }
  };
  
  return store;
}

// store/index.js
import { createStoreWithLogger } from '../utils/logger';

export const store = createStoreWithLogger({
  count: 0,
  user: null
});
```

## 🧪 Testing Setup

### Jest Configuration

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.js'],
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1'
  }
};

// src/setupTests.js
import '@testing-library/jest-dom';
```

### Basic Test Example

```javascript
// __tests__/store.test.js
import { renderHook, act } from '@testing-library/react';
import createStore from 'react-constore';

describe('Store Setup', () => {
  it('should initialize with correct values', () => {
    const store = createStore({
      count: 0,
      user: { name: 'Guest' }
    });
    
    expect(store.getState('count')).toBe(0);
    expect(store.getState('user')).toEqual({ name: 'Guest' });
  });
  
  it('should work with hooks', () => {
    const store = createStore({ count: 0 });
    
    const { result } = renderHook(() => store.useStoreKey('count'));
    
    act(() => {
      result.current[1](5); // setCount(5)
    });
    
    expect(result.current[0]).toBe(5);
  });
});
```

## 🔍 Verification

After setup, verify everything works correctly:

```jsx
// components/SetupTest.jsx
import { store } from '../store';

function SetupTest() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    <div style={{ padding: '20px', border: '1px solid #ccc' }}>
      <h3>Setup Verification</h3>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
      <p>
        {count > 0 ? '✅ React ConStore is working!' : '⏳ Click to test...'}
      </p>
    </div>
  );
}

export default SetupTest;
```

## 🚨 Common Setup Issues

### Issue 1: "Cannot read properties of undefined"

```jsx
// ❌ Wrong - Missing 'use client' in Next.js
import createStore from 'react-constore';

// ✅ Correct - Add 'use client' directive
'use client';
import createStore from 'react-constore';
```

### Issue 2: SSR Hydration Mismatch

```jsx
// ❌ Wrong - Server/client state mismatch
const store = createStore({
  timestamp: Date.now() // Different on server vs client!
});

// ✅ Correct - Consistent initial state
const store = createStore({
  timestamp: 0 // Same on server and client
});

// Set dynamic values after hydration
useEffect(() => {
  store.setState({ timestamp: Date.now() });
}, []);
```

### Issue 3: TypeScript Errors

```typescript
// ❌ Wrong - No type definition
const store = createStore({ count: 0 });
const [user] = store.useStoreKey('user'); // TS Error!

// ✅ Correct - Define complete interface
interface AppState {
  count: number;
  user?: { name: string };
}

const store = createStore<AppState>({ count: 0 });
```

## 🎯 Next Steps

Now that you have React ConStore installed and configured:

1. **📖 Read the [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)** - Build your first app
2. **🎣 Learn the [[useStoreKey() Hook](https://claude.ai/chat/useStoreKey-Hook)](useStoreKey-Hook)** - Most commonly used hook
3. **🔧 Explore [[Core Concepts](https://claude.ai/chat/Core-Concepts)](Core-Concepts)** - Understand the fundamentals

---

**Need help?** Check our [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) guide or [[open an issue](https://github.com/mostafarastegar/react-constore/issues)](https://github.com/mostafarastegar/react-constore/issues).

← [[Back to Home](https://claude.ai/chat/Home)](Home) | [[Next: Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide) →