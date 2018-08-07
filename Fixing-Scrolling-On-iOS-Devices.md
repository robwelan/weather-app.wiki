Here's a thing I forgot to include in the book. Fixing scrolling on iOS.

Without the fix, the vertical scrolling on iOS can be both jittery and sections of the UI may not even be painted without a lot of dragging effort by one's thumb. Not cool.

The fix is simple.

Inside the src/index.css, add `-webkit-overflow-scrolling: touch;` to the "body, html" styling. This styling should end up looking like this once you're done:
  `body, html {
    width: 100%;
    overflow-x: hidden;
    -webkit-overflow-scrolling: touch;
  }`

Once you deploy the code, and refresh your browser's cache (on iOS), you should find that the page scrolls smoothly.

Sigh.