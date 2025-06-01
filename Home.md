<html><head></head><body><h1>🚀 React ConStore Wiki</h1>
<blockquote>
<p>⚡ <strong>Ultra-lightweight state management for React 18+ applications (~950B gzipped)</strong></p>
</blockquote>
<p>Welcome to the comprehensive guide for React ConStore! This wiki will help you master modern React state management with minimal overhead.</p>
<h2>📊 Quick Stats</h2>

📦 NPM Package | 📏 Bundle Size | ⭐ GitHub Stars | 📥 Downloads
-- | -- | -- | --
react-constore | ~950B gzipped | ⭐ Star us! | 📈 NPM Trends


<h2>🚀 Quick Start</h2>
<pre><code class="language-bash">npm install react-constore
</code></pre>
<pre><code class="language-jsx">'use client'; // for Next.js App Router

import createStore from 'react-constore';

// 1. Create your store
const store = createStore({
  count: 0,
  user: { name: 'Guest', age: 25 }
});

// 2. Use in components
function Counter() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    &lt;div&gt;
      &lt;h2&gt;Count: {count}&lt;/h2&gt;
      &lt;button onClick={() =&gt; setCount(count + 1)}&gt;
        Increment
      &lt;/button&gt;
    &lt;/div&gt;
  );
}

// 3. Components automatically sync! 🎉
</code></pre>
<h2>📚 Wiki Navigation</h2>
<h3>🏁 Getting Started</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Installation-Setup">Installation &amp; Setup</a></strong> - Get up and running in minutes</li>
<li><strong><a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a></strong> - Your first React ConStore app</li>
<li><strong><a href="https://claude.ai/chat/Core-Concepts">Core Concepts</a></strong> - Understanding the fundamentals</li>
</ul>
<h3>🎣 Hooks &amp; API</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/useStoreKey-Hook">useStoreKey() Hook</a></strong> - Subscribe to single values</li>
<li><strong><a href="https://claude.ai/chat/useStoreKeys-Hook">useStoreKeys() Hook</a></strong> - Subscribe to multiple values</li>
<li><strong><a href="https://claude.ai/chat/useStore-Hook">useStore() Hook</a></strong> - Subscribe to entire state</li>
<li><strong><a href="https://claude.ai/chat/Store-API-Reference">Store API Reference</a></strong> - Direct store access methods</li>
</ul>
<h3>🔧 Advanced Usage</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Advanced-Patterns">Advanced Patterns</a></strong> - Computed values, actions, middleware</li>
<li><strong><a href="https://claude.ai/chat/React-18-Features">React 18+ Features</a></strong> - Concurrent features &amp; automatic batching</li>
<li><strong><a href="https://claude.ai/chat/TypeScript-Guide">TypeScript Guide</a></strong> - Full type safety implementation</li>
</ul>
<h3>🌐 Framework Integration</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/NextJS-Integration">Next.js Integration</a></strong> - App Router, SSR, and more</li>
<li><strong><a href="https://claude.ai/chat/React-Native-Support">React Native Support</a></strong> - Mobile app state management</li>
</ul>
<h3>🔄 Migration &amp; Comparison</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Migration-Guide">Migration Guide</a></strong> - From Redux, Zustand, Context API</li>
<li><strong><a href="https://claude.ai/chat/Bundle-Size-Comparison">Bundle Size Comparison</a></strong> - Performance metrics</li>
<li><strong><a href="https://claude.ai/chat/When-to-Use-vs-Alternatives">When to Use vs Alternatives</a></strong> - Decision guide</li>
</ul>
<h3>🛠️ Best Practices &amp; Help</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Best-Practices">Best Practices</a></strong> - Do's and don'ts</li>
<li><strong><a href="https://claude.ai/chat/Testing-Guide">Testing Guide</a></strong> - Unit and integration testing</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></strong> - Common issues and solutions</li>
<li><strong><a href="https://claude.ai/chat/Performance-Tips">Performance Tips</a></strong> - Optimization strategies</li>
</ul>
<h2>🔗 Quick Links</h2>
<ul>
<li>📖 <strong><a href="https://github.com/mostafarastegar/react-constore">GitHub Repository</a></strong></li>
<li>📦 <strong><a href="https://www.npmjs.com/package/react-constore">NPM Package</a></strong></li>
<li>🐛 <strong><a href="https://github.com/mostafarastegar/react-constore/issues">Issues &amp; Support</a></strong></li>
<li>💬 <strong><a href="https://github.com/mostafarastegar/react-constore/discussions">Discussions</a></strong></li>
</ul>
<h2>🆘 Need Help?</h2>
<ul>
<li>📖 <strong>Start with:</strong> <a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a></li>
<li>🤔 <strong>Migrating?</strong> Check out <a href="https://claude.ai/chat/Migration-Guide">Migration Guide</a></li>
<li>🐛 <strong>Having issues?</strong> See <a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></li>
<li>💡 <strong>Best practices:</strong> Read our <a href="https://claude.ai/chat/Best-Practices">Best Practices</a> guide</li>
</ul>
<hr>
<p><strong>Made with ❤️ for the React community</strong></p>
<p><em>Last updated: June 2025</em></p></body></html># 🚀 React ConStore Wiki

> ⚡ **Ultra-lightweight state management for React 18+ applications (~950B gzipped)**

Welcome to the comprehensive guide for React ConStore! This wiki will help you master modern React state management with minimal overhead.

## 📊 Quick Stats

| 📦 NPM Package | 📏 Bundle Size | ⭐ GitHub Stars | 📥 Downloads |
|----------------|----------------|-----------------|--------------|
| [[react-constore](https://www.npmjs.com/package/react-constore)](https://www.npmjs.com/package/react-constore) | **~950B gzipped** | [[⭐ Star us!](https://github.com/mostafarastegar/react-constore/stargazers)](https://github.com/mostafarastegar/react-constore/stargazers) | [[📈 NPM Trends](https://npmtrends.com/react-constore)](https://npmtrends.com/react-constore) |

## ✨ Why React ConStore?

```jsx
// Traditional React state management ❌
const [count, setCount] = useState(0);
const [user, setUser] = useState({ name: 'Guest' });
const [todos, setTodos] = useState([]);
// Props drilling nightmare... 😱

// With React ConStore ✅
const store = createStore({
  count: 0,
  user: { name: 'Guest' },
  todos: []
});

// Use anywhere, anytime 🎉
const [count, setCount] = store.useStoreKey('count');
```

## 🎯 Key Features

| Feature | Description | Benefit |
|---------|-------------|---------|
| 🪶 **Ultra Lightweight** | Less than 1KB gzipped | Faster bundle, better performance |
| ⚛️ **React 18/19 Ready** | Concurrent features, automatic batching | Future-proof your app |
| 🎯 **Smart Re-renders** | Deep equality checks | Only render when data actually changes |
| 🔍 **Selective Subscriptions** | Subscribe to specific keys | Granular control over updates |
| 📝 **Full TypeScript** | Complete type safety | Catch bugs at compile time |
| 🌐 **SSR Compatible** | Next.js 13+ App Router | Server-side rendering support |

## 🚀 Quick Start

```bash
npm install react-constore
```

```jsx
'use client'; // for Next.js App Router

import createStore from 'react-constore';

// 1. Create your store
const store = createStore({
  count: 0,
  user: { name: 'Guest', age: 25 }
});

// 2. Use in components
function Counter() {
  const [count, setCount] = store.useStoreKey('count');
  
  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}

// 3. Components automatically sync! 🎉
```

## 📚 Wiki Navigation

### 🏁 Getting Started
- **[[Installation & Setup](https://claude.ai/chat/Installation-Setup)](Installation-Setup)** - Get up and running in minutes
- **[[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)** - Your first React ConStore app
- **[[Core Concepts](https://claude.ai/chat/Core-Concepts)](Core-Concepts)** - Understanding the fundamentals

### 🎣 Hooks & API
- **[[useStoreKey() Hook](https://claude.ai/chat/useStoreKey-Hook)](useStoreKey-Hook)** - Subscribe to single values
- **[[useStoreKeys() Hook](https://claude.ai/chat/useStoreKeys-Hook)](useStoreKeys-Hook)** - Subscribe to multiple values  
- **[[useStore() Hook](https://claude.ai/chat/useStore-Hook)](useStore-Hook)** - Subscribe to entire state
- **[[Store API Reference](https://claude.ai/chat/Store-API-Reference)](Store-API-Reference)** - Direct store access methods

### 🔧 Advanced Usage
- **[[Advanced Patterns](https://claude.ai/chat/Advanced-Patterns)](Advanced-Patterns)** - Computed values, actions, middleware
- **[[React 18+ Features](https://claude.ai/chat/React-18-Features)](React-18-Features)** - Concurrent features & automatic batching
- **[[TypeScript Guide](https://claude.ai/chat/TypeScript-Guide)](TypeScript-Guide)** - Full type safety implementation

### 🌐 Framework Integration
- **[[Next.js Integration](https://claude.ai/chat/NextJS-Integration)](NextJS-Integration)** - App Router, SSR, and more
- **[[React Native Support](https://claude.ai/chat/React-Native-Support)](React-Native-Support)** - Mobile app state management

### 🔄 Migration & Comparison
- **[[Migration Guide](https://claude.ai/chat/Migration-Guide)](Migration-Guide)** - From Redux, Zustand, Context API
- **[[Bundle Size Comparison](https://claude.ai/chat/Bundle-Size-Comparison)](Bundle-Size-Comparison)** - Performance metrics
- **[[When to Use vs Alternatives](https://claude.ai/chat/When-to-Use-vs-Alternatives)](When-to-Use-vs-Alternatives)** - Decision guide

### 🛠️ [Best Practices](https://claude.ai/chat/Best-Practices) & Help
- **[Best Practices](Best-Practices)** - Do's and don'ts
- **[[Testing Guide](https://claude.ai/chat/Testing-Guide)](Testing-Guide)** - Unit and integration testing
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions
- **[[Performance Tips](https://claude.ai/chat/Performance-Tips)](Performance-Tips)** - Optimization strategies

## 🔗 Quick Links

- 📖 **[[GitHub Repository](https://github.com/mostafarastegar/react-constore)](https://github.com/mostafarastegar/react-constore)**
- 📦 **[[NPM Package](https://www.npmjs.com/package/react-constore)](https://www.npmjs.com/package/react-constore)**
- 🐛 **[[Issues & Support](https://github.com/mostafarastegar/react-constore/issues)](https://github.com/mostafarastegar/react-constore/issues)**
- 💬 **[[Discussions](https://github.com/mostafarastegar/react-constore/discussions)](https://github.com/mostafarastegar/react-constore/discussions)**

## 🆘 Need Help?

- 📖 **Start with:** [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)
- 🤔 **Migrating?** Check out [[Migration Guide](https://claude.ai/chat/Migration-Guide)](Migration-Guide)
- 🐛 **Having issues?** See [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- 💡 **Best practices:** Read our [[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices) guide

---

**Made with ❤️ for the React community**

*Last updated: June 2025*