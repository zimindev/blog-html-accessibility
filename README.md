# HTML Accessibility: Keyboard, alt Texts and ARIA ♿

![HTML Accessibility: Keyboard, alt Texts and ARIA](cover.png)

> A practical start in web accessibility: focus, keyboard, alt texts, labels, live regions and when not to use ARIA.

📖 Read on the blog: [blog.zimin.dev/html-accessibility-basics-aria-keyboard-alt](https://blog.zimin.dev/html-accessibility-basics-aria-keyboard-alt/)

▶️ Live demo: [zimindev.github.io/blog-html-accessibility](https://zimindev.github.io/blog-html-accessibility/)

Hi, friends! An accessible site is convenient for a person with a screen reader, with a broken arm, with a baby in one hand or in bright sun. And good HTML gives a large part of it for free.

## The five-minute test

- Put the mouse aside and go through the page with Tab, Enter and Esc.
- Is it always visible where the focus is?
- Zoom the page to 200%. Is everything in place?
- Turn off the images. Is the meaning still clear?
- Run Lighthouse in Chrome DevTools, the Accessibility section.

## A button must be a button

Try to reach each one with Tab and press it with Enter or Space:

```html
<p>
  <span class="fake" onclick="count('fake')">Fake button</span>
  <button type="button" onclick="count('real')">Real button</button>
</p>
<p id="log" role="status">Nothing pressed yet.</p>
```

```javascript
function count(name) {
  document.querySelector('#log').textContent = 'Pressed: ' + name;
}
```

```css
.fake {
  display: inline-block;
  padding: 12px 22px;
  background: #da3633;
  border-radius: 10px;
  cursor: pointer;
}

:focus-visible { outline: 3px solid #ffcf5c; outline-offset: 3px; }
```

The fake one is available only for the mouse. The tag `<button>` gives the focus, the keyboard and the role "button" at once.

## alt: what to write

- An informative photo: what is important on it. "Olena gives a lecture", not "photo1".
- A picture in a link: where it leads.
- Decoration: an empty `alt=""`, and the reader will skip it.
- Do not begin with "Picture of": the reader says it itself.

## An icon without text

```html
<button type="button" aria-label="Close">
  <span aria-hidden="true">✕</span>
</button>
```

## Text only for screen readers

```html
<a href="#">Read more<span class="visually-hidden"> about web accessibility</span></a>
```

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
```

Do not use `display: none` for this: it hides the text from everyone.

## ARIA: the less, the better

The first rule of ARIA: if there is a suitable HTML tag, use it. ARIA changes only what the reader *says*, but does not add behaviour.

```html
<!-- bad: the role is there, but the keyboard does not work -->
<div role="button">Send</div>

<!-- good -->
<button type="button">Send</button>

<!-- ARIA is really useful for a state -->
<button type="button" aria-expanded="false" aria-controls="menu">Menu</button>

<!-- and for messages that appear without a page reload -->
<p role="status">The product is in the cart</p>
```

Remember to change `aria-expanded` in JavaScript when the menu opens.

## Forms and colours

- Each field has a `<label>`.
- Errors are marked with text, not only with red.
- The contrast of normal text is at least 4.5:1.

## Automatic checks are not everything

Lighthouse can give 100 points to a page that is impossible to use from the keyboard. So the test from the beginning of the article is still the most useful.

Read more: [Accessibility on MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-a-button-must-be-a-button.html](examples/01-a-button-must-be-a-button.html)
- [02-a-button-must-be-a-button.js](examples/02-a-button-must-be-a-button.js)
- [03-a-button-must-be-a-button.css](examples/03-a-button-must-be-a-button.css)
- [04-an-icon-without-text.html](examples/04-an-icon-without-text.html)
- [05-text-only-for-screen-readers.html](examples/05-text-only-for-screen-readers.html)
- [06-text-only-for-screen-readers.css](examples/06-text-only-for-screen-readers.css)
- [07-aria-the-less-the-better.html](examples/07-aria-the-less-the-better.html)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
