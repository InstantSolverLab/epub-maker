# EPUB Maker

**Turn your manuscript into a real ebook in your browser. It's free, works offline, and never uploads your book.**

**[Open EPUB Maker →](https://instantsolverlab.github.io/epub-maker/)**

EPUB Maker is a single HTML file. You can import a Word document (or write from scratch), add a cover, choose how the book looks, and download a standard EPUB 3 file. That file is ready for Amazon KDP, Kobo Writing Life, Apple Books, Google Play Books, Draft2Digital or Smashwords, or for sending straight to your own e-reader.

You don't need an account, a subscription or an installer, and the ebook has no watermark. Once the page has loaded, everything runs on your own computer.

---

## Features

**Import your manuscript**
- Word (`.docx`), Markdown (`.md`), plain text (`.txt`), HTML (`.html`), and existing EPUB files if you want to fix up an older ebook
- Drag a file onto the page, or click **Import…**
- In Word files, each **Heading 1** becomes its own chapter, the **Title** style becomes the book title, and pictures come across too
- Sections like a Dedication or Foreword are recognised as front matter, and About the Author goes to the back

**Organise and write**
- The table of contents shows a word count for every chapter, plus running totals for words, pages and reading time
- Reorder chapters by dragging them, or with the arrow buttons
- Add chapters, front matter and back matter
- The title page, copyright page and table of contents page are generated for you
- A simple editor with headings, bold, italic, quotations, lists, pictures, links and scene breaks
- **Split here** turns one long chapter into two. If the line at the split is a short heading, it becomes the new chapter's title.
- Saves automatically as you type

**Book details**
- Title, subtitle, author(s), language, publisher, publication date and ISBN (optional)
- Series name and number, description and keywords
- All of this is written into the EPUB's metadata, and the copyright page fills itself in from it

**Cover**
- Upload your own cover. The ideal size is 1600 × 2560 px, and the app warns you if your image is too small.
- Or make a clean text cover: choose a background colour, light or dark text, serif or sans-serif, and whether the title sits in the middle or at the top

**Style**
- Serif or sans-serif text
- Indented paragraphs (novels) or spaced paragraphs (non-fiction)
- Justified or left-aligned text, with centred or left-aligned chapter titles
- Chapter numbering as "Chapter 1", "Chapter One", "1" or none
- A choice of scene-break symbols
- Small capitals on the opening words and an optional drop cap
- A live sample that updates as you change settings

**Preview and check**
- Page through the book on a phone, e-reader or tablet, jump to any chapter, and make the text bigger or smaller
- **Check** counts your chapters, words and images, and flags a missing title or author, a missing cover, empty chapters, an ISBN that doesn't look right, and oversized images

**Download**
- A standard **EPUB 3** file that also includes an NCX table of contents, so older e-readers can read it too

**More than one book**
- Keep several books on the same device and switch between them from the menu at the top

---

## How to use it

1. Open **https://instantsolverlab.github.io/epub-maker/**
2. Click **Import…** or drag in your Word file (you can also start typing a new book)
3. Check your chapters in the **Contents** list and tidy them up in **Write**
4. Fill in **Details** (title, author, description and so on)
5. Add a **Cover**: upload one, or make a text cover
6. Choose the look in **Style**
7. Read it through in **Preview**
8. Open **Check**, then click **Download EPUB**

Then upload the `.epub` to your store of choice, or copy it to your e-reader.

### Tips for Word documents
- Use **Heading 1** for chapter titles. If a document has no Heading 1, Heading 2 is used instead.
- Use the **Title** style for the book's title.
- In plain text files, lines such as "Chapter 1" or "Chapter One" are used to start new chapters.

---

## Privacy

- **Nothing is uploaded.** Your files are read, and the ebook is built, entirely inside your browser.
- Your books are saved only in this browser on this device, using the browser's own storage.
- Clearing your browser's site data removes the saved books, so keep your original manuscript and the EPUBs you download.

## Use it fully offline

The live link works offline once the page has loaded. If you'd rather keep your own copy:

1. Download the HTML file from this repository
2. Open it in your browser by double-clicking it

The whole app is in that one file, and it doesn't need an internet connection.

---

## Good to know

- Every reading app displays books a little differently, so Preview is a close guide rather than an exact match for each device.
- Stores have their own rules for covers, metadata and content. Check your store's guidelines before you publish.

## Built with

- [mammoth](https://github.com/mwilliamson/mammoth.js) (BSD-2-Clause) for reading Word documents
- [fflate](https://github.com/101arrowz/fflate) (MIT) for creating and reading EPUB/ZIP files

Both are bundled into the HTML file, so nothing is loaded from the internet.

## License

MIT. Free to use, share and modify.
