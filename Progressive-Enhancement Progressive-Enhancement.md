# Progressive Enhancement

## What is it?

At its core, progressive enhancement is the _fine art_ of adding or enabling features based on platform support. To give an example, take this layout:

```CSS
.layout {
  display: flex;
  flex-wrap: wrap;
}

@supports(display: grid) {
  .layout {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(5rem, 1fr));
    grid-gap: 1rem 2.5rem;
  }
}
```

When supported, it uses CSS Grid — which is a _relatively_ new CSS property. In a modern browser like Chrome of Firefox, this will display just fine. In older browsers, the layout will nicely fall back to flexbox.

## What purpose does it serve?

One of the main utilities of progressively enhancing a web page is to be able to give newer browsers newer features, to improve the looks of user experience of the website.

<!-- We've only talked about CSS up until now, but progressive enhancement is something often implemented in JavaScript as well. A 'low-hanging fruit'-example would be the `fetch` API. -->
