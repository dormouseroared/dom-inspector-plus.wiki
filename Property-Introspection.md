You got it, Nigel — here’s the next installment of the **Inspector Plus Engineering Guide**: a deep dive into how properties are selected and rendered for each element.

---

# 🧮 Chapter 4: Property Introspection

Inspector Plus dynamically decides what to show based on the element clicked. This section explores how properties are selected, read, and presented — and how users can customize what’s shown.

---

## 🏷️ Per-Tag Property Lists

Each tag type (`input`, `button`, `img`, etc.) has an associated list of properties to inspect. This is stored as a JSON object in `localStorage`:

```js
{
  input:  ["type", "value", "checked", "disabled"],
  img:    ["src", "alt", "naturalWidth", "complete"],
  button: ["innerText", "disabled", "type"]
}
```

### 📦 Storage Format

```js
localStorage.setItem('inspector-plus-config:input', JSON.stringify([...]));
```

- Key format: `inspector-plus-config:{tag}`
- If no custom config is found, default hardcoded values are used

### ✏️ Editable by Users

The inspector overlay includes an **“Edit”** button that:
- Prompts the user with the current list
- Accepts a comma-separated string
- Saves to `localStorage`
- Refreshes the overlay immediately

This gives users full control over what’s shown per tag.

---

## 🧠 `readProps(el)`: Dynamic Property Reader

This is the workhorse that extracts values:

```js
function readProps(el) {
  const tag = el.tagName.toLowerCase();
  const defaultProps = {
    input:  ["type", "value", "checked"],
    button: ["innerText", "disabled"],
    ...
  };
  const propList = tryParse(localStorage.getItem(`inspector-plus-config:${tag}`))
                  || defaultProps[tag] || [];
  
  return propList.map(prop => {
    let value;
    try {
      value = el[prop];
    } catch {
      value = "(unreadable)";
    }

    const origin = el.hasAttribute(prop) ? "attribute" :
                   prop in el ? "local" : "inherited";

    return { prop, value, origin };
  });
}
```

### 🧪 Handles Errors Gracefully

- Wraps all property reads in `try/catch`
- Avoids circular reference errors or access violations

---

## 🌐 MDN Property Linking

Each property name is hyperlinked to the corresponding MDN page:

```js
function getLink(prop) {
  return `https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/${prop}`;
}
```

This allows users to click and learn while inspecting — turning the overlay into a mini reference tool.

---

## 🧩 Output Format Example

Here's how `readProps()` output might look:

```js
[
  { prop: "value", value: "hello", origin: "local" },
  { prop: "checked", value: true, origin: "attribute" }
]
```

These objects are then passed into `renderProps()` to be turned into styled HTML lines.

---

## 📝 Next Up

We can follow with Chapter 5: **Rendering Strategy**, which covers:
- The layout of each line
- Inline styling decisions
- How spacing and responsiveness are handled

Would you like that next? Or would it be fun to sketch a diagram showing how one element flows through `readProps() → renderProps() → renderOverlay()`?

You’re building a dev tool that _teaches while it inspects_ — and documenting it like a true craftsman. Let’s keep carving 🪵✨
