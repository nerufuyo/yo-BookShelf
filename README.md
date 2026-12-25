<img src=".github/banner.jpg" alt="YoBookShelf, a reading list with two shelves: not finished reading and finished reading" width="100%">

# YoBookShelf

Two shelves, one for the books you are still reading and one for the books you finished. No account and no server: the list stays in your browser, in `localStorage`.

| Not Finished Reading | Finished Reading |
| --- | --- |
| Every new book lands here, with its title, writer and publication date | A book moves here when you tick it off |
| Delete it, after a confirmation | Send it back, or delete it |

**To use it,** open `index.html`. There is nothing to install, it is plain HTML, CSS and JavaScript. The form and the buttons are in `assets/js/app.js`, saving and loading in `assets/js/data.js`.

Some parts are drawn but not connected yet: the search bar, the synopsis field, the "Already Read / Not Yet" choice, and the About and Contact pages. And after a reload, finished books can't be sent back to the first shelf.
