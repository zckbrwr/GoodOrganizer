# GoodOrganizer

A drag-and-drop organizer for your Goodreads **Want to Read** shelf.

Goodreads' shelf position system makes it hard to plan what to read next once your list grows past a few dozen books. GoodOrganizer loads your Goodreads export and gives you a visual board of covers you can sort into folders, reorder by dragging, tag, and filter.

It is a single HTML file. There is nothing to install, no account, and no server. Your data never leaves your browser.

**[Open GoodOrganizer in your browser →](https://zckbrwr.github.io/GoodOrganizer/GoodOrganizer.html)**

## Features

- **Folders with an order.** Every book lives in one folder. Drag covers to reorder them, or drop a cover on a folder name to move it. An "All folders" view shows every folder as a lane so you can drag between them.
- **Tags.** Your Goodreads sub-shelves come in as tags, and you can add your own. A book can have many tags.
- **Multi-select.** Cmd/Ctrl-click or Shift-click covers, then move, tag, or mark the whole selection at once. Dragging a selected cover brings the rest along.
- **Filters.** Fiction or nonfiction, genre, page count range, publication year range, and books still missing a cover.
- **Covers fetched automatically** from Open Library, Amazon, and Apple Books. If you don't like one, pick from every edition's cover or paste an image link.
- **Automatic genres.** Each book is marked fiction or nonfiction and gets up to three genre tags, such as Mystery & Thriller, Science Fiction, History, or Biography & Memoir. They come from Open Library subjects, library classification codes, and Apple Books genres, and run in the background as soon as your list loads. Click a genre in the sidebar to filter by it. Fix any book from its ⋯ menu, or add and remove genres for a whole selection at once. Your fixes are kept when you load a new export.
- **Cover size slider**, search, and folder sorting by title, author, year, length, or date added.
- **Safe re-imports.** Load a fresh export any time. Your folders, order, tags, and covers are kept, new books land in Unsorted, and books that left your shelf are set aside rather than deleted.
- **Export** your ordered list as CSV, or back up and restore everything as JSON.

## How to use it

1. Open the [online version](https://zckbrwr.github.io/GoodOrganizer/GoodOrganizer.html), or download [`GoodOrganizer.html`](GoodOrganizer.html) and open it from your computer.
2. Export your library from Goodreads:
   - Go to **My Books** on goodreads.com.
   - In the left column under **Tools**, click **Import and export**.
   - Click **Export Library**, wait a moment, then download the CSV.
3. Drag the CSV onto the GoodOrganizer page, or click **Load Goodreads export**.

Only books on your **to-read** shelf are loaded. Covers and genres fill in as you scroll.

To update later, export again from Goodreads and load the new file. Everything you've arranged is kept.

## Where your data is stored

Everything saves automatically in your browser's local storage for this page. It stays until you clear your browser's site data.

- Each browser keeps its own copy, so use the same browser each time.
- The online version and a downloaded copy also keep separate data, so pick one and stick with it.
- Use **Back up (JSON)** to move your setup to another browser or computer, or as insurance. Safari may clear storage for pages you haven't opened in a while.
- GoodOrganizer cannot write back to Goodreads. Goodreads has no public API, and its import ignores shelf positions. Think of GoodOrganizer as your planning board and Goodreads as the source of what's on your list.

## Privacy

The page talks only to public book-data services to look up covers and genres: Open Library, Amazon's cover image server, Apple's iTunes Search API, and Google Books as a last resort. It sends book titles, authors, and ISBNs. It never sends your Goodreads export, your ratings, or anything identifying you.

## Built with

- [PapaParse](https://www.papaparse.com/) for CSV parsing
- [SortableJS](https://sortablejs.github.io/Sortable/) for drag and drop
- [Open Library](https://openlibrary.org/developers/api) covers and search APIs

## License

[MIT](LICENSE)
