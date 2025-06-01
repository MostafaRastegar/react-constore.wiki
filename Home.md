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
