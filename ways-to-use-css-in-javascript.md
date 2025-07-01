<html><body>
<!--StartFragment--><html><head></head><body><p>Great question! There are <strong>several ways</strong> to style elements in JavaScript, each with different tradeoffs. You’re currently using <strong>direct DOM <code>.style</code> assignment</strong>, which is simple but has limitations. Let’s walk through the main alternatives, compare them, and show how your example can be written in each.</p>
<hr>
<h2>🎯 Your current approach: <strong>Direct style assignment</strong></h2>
<pre><code class="language-js">const header = document.createElement('div')
header.style.display = 'flex'
header.style.justifyContent = 'space-between'
header.style.alignItems = 'center'
header.style.marginBottom = '6px'
</code></pre>
<h3>✅ Pros:</h3>
<ul>
<li>
<p>Easy and explicit</p>
</li>
<li>
<p>Styles are scoped to that one element</p>
</li>
<li>
<p>No external CSS required</p>
</li>
</ul>
<h3>❌ Cons:</h3>
<ul>
<li>
<p>Verbose</p>
</li>
<li>
<p>Hard to reuse</p>
</li>
<li>
<p>Can’t do pseudo-classes (<code>:hover</code>, etc.)</p>
</li>
<li>
<p>No media queries or theming</p>
</li>
</ul>
<hr>
<h2>🅰️ Alternative 1: <strong>Use <code>Object.assign</code> or a style object</strong></h2>
<pre><code class="language-js">const header = document.createElement('div')
Object.assign(header.style, {
  display: 'flex',
  justifyContent: 'space-between',
  alignItems: 'center',
  marginBottom: '6px'
})
</code></pre>
<h3>✅ Pros:</h3>
<ul>
<li>
<p>Cleaner and shorter</p>
</li>
<li>
<p>Easier to extract or reuse style objects</p>
</li>
<li>
<p>Fully native</p>
</li>
</ul>
<h3>❌ Cons:</h3>
<ul>
<li>
<p>Still limited to inline styles</p>
</li>
<li>
<p>No pseudo-classes/media queries</p>
</li>
</ul>
<hr>
<h2>🅱️ Alternative 2: <strong>Apply a CSS class (with <code>classList</code>)</strong></h2>
<pre><code class="language-js">const style = document.createElement('style')
style.textContent = `
  .dom-inspector-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
  }
`
document.head.appendChild(style)

const header = document.createElement('div')
header.classList.add('dom-inspector-header')
</code></pre>
<h3>✅ Pros:</h3>
<ul>
<li>
<p>CSS is separate and clean</p>
</li>
<li>
<p>Can use pseudo-classes, animations, etc.</p>
</li>
<li>
<p>Can be reused across elements</p>
</li>
</ul>
<h3>❌ Cons:</h3>
<ul>
<li>
<p>Requires managing CSS strings or <code>&lt;style&gt;</code> blocks</p>
</li>
<li>
<p>Slightly more complex to inject dynamically</p>
</li>
</ul>
<hr>
<h2>🅲 Alternative 3: <strong>Use Shadow DOM with internal <code>&lt;style&gt;</code></strong></h2>
<p>If you’re using Shadow DOM:</p>
<pre><code class="language-js">const style = document.createElement('style')
style.textContent = `
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
  }
`

const header = document.createElement('div')
header.className = 'header'

shadowRoot.appendChild(style)
shadowRoot.appendChild(header)
</code></pre>
<h3>✅ Pros:</h3>
<ul>
<li>
<p>CSS is fully encapsulated</p>
</li>
<li>
<p>Cannot be overridden by page CSS</p>
</li>
<li>
<p>Enables full CSS syntax</p>
</li>
</ul>
<h3>❌ Cons:</h3>
<ul>
<li>
<p>Only works inside Shadow DOM</p>
</li>
<li>
<p>More initial setup</p>
</li>
</ul>
<hr>
<h2>🅳 Alternative 4: <strong>CSS-in-JS Libraries (React ecosystem)</strong></h2>
<p>For example, with <a href="https://emotion.sh">Emotion</a> or <a href="https://styled-components.com/">styled-components</a>:</p>
<pre><code class="language-jsx">const Header = styled.div`
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
`
</code></pre>
<h3>✅ Pros:</h3>
<ul>
<li>
<p>Clean, powerful, and reusable</p>
</li>
<li>
<p>Can conditionally style via props</p>
</li>
<li>
<p>Excellent in React</p>
</li>
</ul>
<h3>❌ Cons:</h3>
<ul>
<li>
<p>Not applicable to vanilla JS</p>
</li>
<li>
<p>Requires build setup, bundlers</p>
</li>
</ul>
<hr>
<h2>🅴 Alternative 5: <strong>Template string literal (for bundling or testing)</strong></h2>
<p>If you plan to extract all CSS at once:</p>
<pre><code class="language-js">const CSS = `
  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
  }
`

const style = document.createElement('style')
style.textContent = CSS
document.head.appendChild(style)
</code></pre>
<hr>
<h2>🔚 Summary Table</h2>

Method | Reusable | Supports :hover | Shadow-safe | Simplicity
-- | -- | -- | -- | --
.style.property = value | ❌ | ❌ | ✅ | ✅✅✅
Object.assign() | ❌ | ❌ | ✅ | ✅✅
.classList + <style> tag | ✅ | ✅ | ✅ | ✅✅
Shadow DOM + <style> | ✅✅ | ✅ | ✅✅✅ | ✅
CSS-in-JS (React) | ✅✅✅ | ✅ | depends | ❌


<hr>
<h3>🔧 Suggestion for Your Case</h3>
<p>If you're not using a framework, the <strong>best all-around balance</strong> is:</p>
<ul>
<li>
<p>Use <code>classList</code> + a dynamically injected <code>&lt;style&gt;</code> tag</p>
</li>
<li>
<p>Or go all-in on <strong>Shadow DOM with scoped <code>&lt;style&gt;</code></strong>, if you want insulation</p>
</li>
</ul>
<p>Let me know if you want to extract your current inline styles into a scoped <code>&lt;style&gt;</code> block!</p></body></html><!--EndFragment-->
</body>
</html>