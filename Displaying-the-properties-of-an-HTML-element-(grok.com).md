Yes, you can display the properties of an HTML element in a neat, structured way using vanilla JavaScript. Below, I’ll outline methods to retrieve and present an element’s properties (e.g., attributes, styles, dimensions, or other DOM properties) in a readable format, such as an object, table, or formatted string. I’ll provide examples for each approach, along with pros and cons.

### Methods to Display Element Properties

#### 1. **Using the `style` Property to List Inline CSS Properties**
You can iterate over an element’s `style` object to retrieve its inline CSS properties and display them in a structured format.

**Example:**
```javascript
const element = document.getElementById('myElement');
const styleProps = {};

for (let prop in element.style) {
    if (element.style[prop] && typeof element.style[prop] === 'string' && element.style[prop] !== '') {
        styleProps[prop] = element.style[prop];
    }
}

// Display as a formatted object
console.log('Inline CSS Properties:', styleProps);

// Alternative: Display as a table
console.table(styleProps);
```

**Output (if element has inline styles like `style="background-color: blue; font-size: 16px;"`):**
```
Inline CSS Properties:
{
  backgroundColor: "blue",
  fontSize: "16px"
}
```

**Pros:**
- Directly accesses inline CSS properties.
- `console.table` provides a clean, tabular output in the console.
- Easy to filter out empty or irrelevant properties.

**Cons:**
- Only retrieves inline styles (not computed styles or styles from stylesheets).
- The `style` object includes many properties that may be empty, requiring filtering.
- Limited to CSS properties, not other DOM properties.

#### 2. **Using `getComputedStyle` for All CSS Properties**
The `getComputedStyle` method retrieves all CSS properties (inline and from stylesheets) applied to an element.

**Example:**
```javascript
const element = document.getElementById('myElement');
const computedStyles = getComputedStyle(element);
const styleProps = {};

// Limit to a subset of properties to avoid overwhelming output
const propertiesToShow = ['backgroundColor', 'fontSize', 'display', 'margin', 'padding'];

propertiesToShow.forEach(prop => {
    styleProps[prop] = computedStyles[prop];
});

// Display as a formatted object or table
console.log('Computed Styles:', styleProps);
console.table(styleProps);
```

**Output (example):**
```
Computed Styles:
{
  backgroundColor: "rgb(0, 0, 255)",
  fontSize: "16px",
  display: "block",
  margin: "8px",
  padding: "0px"
}
```

**Pros:**
- Captures all applied styles, including those from external stylesheets.
- Flexible for selecting specific properties to display.
- `console.table` makes the output visually structured.

**Cons:**
- `getComputedStyle` returns a large number of properties, so filtering is often necessary.
- Values are returned in computed form (e.g., `rgb(0, 0, 255)` instead of `blue`), which may require parsing.
- Slightly more performance overhead than accessing inline styles.

#### 3. **Listing All DOM Properties with `Object.keys` or `for...in`**
You can retrieve an element’s DOM properties (e.g., `id`, `className`, `tagName`) and display them in a structured way.

**Example:**
```javascript
const element = document.getElementById('myElement');
const domProps = {};

// Select specific properties or iterate over all
const propertiesToShow = ['id', 'className', 'tagName', 'clientWidth', 'clientHeight', 'innerHTML'];

propertiesToShow.forEach(prop => {
    domProps[prop] = element[prop];
});

// Display as a formatted object or table
console.log('DOM Properties:', domProps);
console.table(domProps);
```

**Output (example for `<div id="myElement" class="box">Hello</div>`):**
```
DOM Properties:
{
  id: "myElement",
  className: "box",
  tagName: "DIV",
  clientWidth: 200,
  clientHeight: 100,
  innerHTML: "Hello"
}
```

**Pros:**
- Captures a wide range of DOM properties (not just styles).
- Easy to customize which properties to display.
- `console.table` provides a clean, tabular format.

**Cons:**
- Not all properties are relevant, so filtering is often needed.
- Some properties (e.g., `innerHTML`) may contain large amounts of data, making output unwieldy.
- Requires knowledge of which DOM properties are useful.

#### 4. **Listing Attributes with `getAttributeNames`**
You can retrieve all attributes of an element (e.g., `id`, `class`, `data-*`) and display them in a structured format.

**Example:**
```javascript
const element = document.getElementById('myElement');
const attributes = {};

element.getAttributeNames().forEach(attr => {
    attributes[attr] = element.getAttribute(attr);
});

// Display as a formatted object or table
console.log('Element Attributes:', attributes);
console.table(attributes);
```

**Output (example for `<div id="myElement" class="box" data-info="test"></div>`):**
```
Element Attributes:
{
  id: "myElement",
  class: "box",
  "data-info": "test"
}
```

**Pros:**
- Captures all HTML attributes, including custom ones (e.g., `data-*`).
- Simple and focused on element attributes.
- `console.table` makes the output easy to read.

**Cons:**
- Limited to HTML attributes (doesn’t include computed styles or other DOM properties).
- May include attributes that are not relevant for your use case.

#### 5. **Combining Multiple Property Types**
For a comprehensive view, you can combine inline styles, computed styles, attributes, and DOM properties into a single structured object.

**Example:**
```javascript
const element = document.getElementById('myElement');
const allProps = {
    attributes: {},
    inlineStyles: {},
    computedStyles: {},
    domProperties: {}
};

// Attributes
element.getAttributeNames().forEach(attr => {
    allProps.attributes[attr] = element.getAttribute(attr);
});

// Inline Styles
for (let prop in element.style) {
    if (element.style[prop] && typeof element.style[prop] === 'string' && element.style[prop] !== '') {
        allProps.inlineStyles[prop] = element.style[prop];
    }
}

// Computed Styles (limited to a few for brevity)
const computedStyles = getComputedStyle(element);
['backgroundColor', 'fontSize', 'display'].forEach(prop => {
    allProps.computedStyles[prop] = computedStyles[prop];
});

// DOM Properties
['id', 'className', 'tagName', 'clientWidth'].forEach(prop => {
    allProps.domProperties[prop] = element[prop];
});

// Display as a formatted object or table
console.log('All Element Properties:', allProps);
console.table(allProps);
```

**Output (example):**
```
All Element Properties:
{
  attributes: { id: "myElement", class: "box" },
  inlineStyles: { backgroundColor: "blue", fontSize: "16px" },
  computedStyles: { backgroundColor: "rgb(0, 0, 255)", fontSize: "16px", display: "block" },
  domProperties: { id: "myElement", className: "box", tagName: "DIV", clientWidth: 200 }
}
```

**Pros:**
- Comprehensive view of an element’s properties.
- Customizable to include only the properties you need.
- Structured output is ideal for debugging or analysis.

**Cons:**
- Can produce large output, especially with computed styles.
- Requires more code to organize and filter properties.
- May include redundant or irrelevant data if not carefully curated.

### Tips for Neat, Structured Output
- **Use `console.table`:** It displays objects in a tabular format, making it easier to read in the console.
- **Filter Properties:** Limit the properties displayed to avoid overwhelming output (e.g., select specific CSS or DOM properties).
- **JSON Formatting:** Use `JSON.stringify(allProps, null, 2)` for a nicely formatted JSON string in the console or for display in the DOM.
- **Display in the DOM:** Create a `<pre>` or `<table>` element to render the properties on the page for user-facing output.

**Example (Displaying in the DOM):**
```javascript
const element = document.getElementById('myElement');
const styleProps = {};
for (let prop in element.style) {
    if (element.style[prop] && typeof element.style[prop] === 'string' && element.style[prop] !== '') {
        styleProps[prop] = element.style[prop];
    }
}

const output = document.createElement('pre');
output.textContent = JSON.stringify(styleProps, null, 2);
document.body.appendChild(output);
```

**Output in DOM (example):**
```html
{
  "backgroundColor": "blue",
  "fontSize": "16px"
}
```

### Recommendations
- Use `getComputedStyle` for CSS properties when you need styles from all sources, but filter to relevant properties.
- Use `getAttributeNames` for attributes or `Object.keys` for DOM properties when focusing on non-style data.
- Combine approaches for a complete view, but keep the output concise to maintain readability.
- Prefer `console.table` for debugging and DOM rendering (e.g., `<pre>` or `<table>`) for user-facing displays.

If you’d like a specific format (e.g., HTML table, JSON file) or have a particular element in mind, let me know, and I can tailor the example further!