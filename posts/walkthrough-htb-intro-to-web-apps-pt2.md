Part 2 of HTB **Introduction to Web Applications**, sections 5–6: **CSS** and **JavaScript**. Together with HTML from Part 1, these are the three languages of every front end. Lab answers are hidden.

## 1. CSS: the look

**CSS (Cascading Style Sheets)** controls how HTML elements look: colours, fonts, spacing, layout, even animations. HTML is the structure and CSS is the paint.

```css
body {
  background-color: black;
}

h1 {
  color: white;
  text-align: center;
}

p {
  font-family: helvetica;
  font-size: 10px;
}
```

### Syntax

Every rule is **`selector { property: value; }`**:

- **Selector:** which elements to style (`body`, `h1`, a class like `.btn`, an ID like `#login`)
- **Property:** what to change (`color`, `height`, `margin`, `padding`, `border`, `position`, `font-size`…)
- **Value:** what to change it to

There are hundreds of properties, including animation ones like `@keyframes`, `animation-duration` and `animation-direction`. Combined with JavaScript, CSS can react to mouse movement and keystrokes. HTB shows a parallax card demo built from nothing but HTML, CSS and JS.

Frameworks like **Bootstrap**, **Bulma** and **Foundation** give developers ready-made styles, so they don't write everything from scratch.

### Security angle

CSS rarely creates a vulnerability on its own, but two lessons matter:

- **Hidden ≠ protected.** `display: none` or `visibility: hidden` only hides an element *visually*. It's still in the page source, and you can unhide it in DevTools in seconds. Admin links, debug panels or form fields that are only "hidden" by CSS are a classic beginner find.
- **CSS can help an attack.** An invisible layer stacked on top of a real button can trick a user into clicking something they can't see (**clickjacking**). Injected CSS can sometimes even leak data from a page.

### The lab question (no answer)

- **The CSS `property: value` to align text left:** look at the example above. The property that centres the `h1` is the same one you need, just with a different value.

## 2. JavaScript: the behaviour

If HTML is the structure and CSS is the look, **JavaScript (JS)** is the **behaviour**: anything that reacts, updates, validates or talks to the server without reloading the page. It mostly runs in the **browser**, but **Node.js** also runs it on the **back end**, so whole apps can be written in JS.

### Loading JavaScript

```html
<!-- inline, inside the page -->
<script type="text/javascript">
  ..JavaScript code..
</script>

<!-- or loaded from a separate file -->
<script src="./script.js"></script>
```

### Changing the page through the DOM

```javascript
document.getElementById("button1").innerHTML = "Changed Text!";
```

This finds the element with `id="button1"` in the **DOM** (from Part 1) and replaces its contents. That's how pages update live: JS edits the DOM, and the browser redraws.

### What JavaScript is used for

- **Updating the page in real time** without reloading
- **Processing user input**, like form validation and search-as-you-type
- **Talking to the back end** with HTTP requests in the background (**Ajax**, or the modern `fetch()`)
- **Animations** that CSS can't do alone

Every modern browser has a **JavaScript engine** built in, so this all runs on the user's machine, fast and without asking the server.

### Frameworks

Writing a big app in plain JS is slow, so developers use frameworks:

| Framework | Notes |
|---|---|
| **Angular** | Full framework by Google, uses TypeScript |
| **React** | UI library by Meta, built from reusable components |
| **Vue** | Lightweight and easy to pick up |
| **jQuery** | Older library that made DOM editing and Ajax simpler, still found on many sites |

Spotting the framework matters on a pentest. Tools like **Wappalyzer** (built into the Pwnbox's Firefox) identify it, and an **old version** may have known vulnerabilities you can look up.

### Security angle: the most important part

JavaScript is where front-end security lives or dies, because it runs on **my** machine:

1. **I can read all of it.** Open DevTools → Sources (or View Source) and the whole script is there. Developers sometimes leave **API keys, hidden endpoints, internal URLs or debug comments** in JS files.
2. **I can change or skip it.** JS validation (like "password must be 8 characters" or "only images allowed") only stops honest users. I can turn off the script, edit it, or send the request directly with Burp. The server must check everything again.
3. **Injected JS runs as the website.** If an attacker can get their own `<script>` onto someone else's page, the browser runs it as if it came from the site. That's **Cross-Site Scripting (XSS)**, which can steal session cookies, act as the user or rewrite the page. The DOM-based XSS from Part 1 is one form of it.
4. **Minified or obfuscated JS isn't hidden.** It's just harder to read. Tools like JS beautifiers turn it back into readable code.

Same rule as Part 1: **anything in the browser belongs to the user, so never trust it.**

## Cheat sheet

```text
HTML = structure · CSS = look · JavaScript = behaviour
CSS rule: selector { property: value; }   e.g. h1 { text-align: center; }
display:none hides, it doesn't protect → check DevTools for hidden elements
<script>…</script> inline  ·  <script src="file.js"></script> external
document.getElementById("id").innerHTML = "…"  → edits the DOM live
Ajax / fetch() = JS talking to the back end without reloading
Frameworks: Angular · React · Vue · jQuery (Wappalyzer spots them + versions)
Read the JS: secrets, endpoints, comments. Client-side checks can be bypassed.
XSS = attacker's JavaScript running as the website in someone else's browser
```

*Introduction to Web Applications: about 35% done. Next: front-end vulnerabilities (sensitive data exposure, HTML injection, XSS, CSRF).*

— Tides
