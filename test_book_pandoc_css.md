---
title:  'Test Book Pandoc CSS'
author:
- Chris Clark
keywords: [book, demo, test, epub, metadata]
abstract: |
  test_book_pandoc.md + lesser used html tags and custom CSS
css: my_epub.css
---

Copyright
=========

This ebook is copyright 2021 Chris Clark

This ebook is © 2021 Chris Clark

Latest version available from
https://github.com/clach04/sample_reading_media


Test Header h1
==============

A test paragraph.

Another test paragraph.

Another Test Header h1
======================

A Test Header h2
----------------

### A Test Header h3

Yet more copy

More complex text
=================

Basic formatting
----------------

### Emphasis

Italic and bold.

Is *emphasis* supported?

What about **strong** support?

Another test with different style indicators, should match above.

Is _emphasis_ supported?

What about __strong__ support?

More formatting
---------------

### preformatted

Are code blocks supported:

    12345678901234567890
    Hello world
    2 == 1 + 1

What about inline `pre formatted text`?

### quoted

Are quoted blocks supported:

> This is a quoted text block.

### Lists

Bullet points:

  * like
  * these

Ordered/numbered lists:

1. like
2. these

### Links

External link to this [ebook project page](https://github.com/clach04/sample_reading_media).

Internal link to [Copyright section](#copyright).

Non-ascii characters
--------------------

### Latin15

Some latin15 characters:

British pound currency £

Euro currency symbol €

München is a city in Germany.

### CJK

Inside the Basic Multilingual Plane (BMP).

10 strokes Kanji for house, 家

### Emoji

Outside the Basic Multilingual Plane (BMP).

Slightly Smiling Face 🙂

Thumbs Up 👍

Dictionary words
================

This section has some words to help test dictionary lookup.

Ostentatiously lookup should work, as should ostentatious.

------------------------

## Other tags

### kbd html tag

Pandoc basic (builtin) CSS does not display kbd as a rectangle/square-box.

  * Single kbd tag <kbd>F10</kbd>
  * Double kbd tag <kbd>Shift</kbd>+<kbd>F10</kbd> - each key has a seperate kbd, not nested
  * Nested-double kbd tag <kbd><kbd>Shift</kbd>+<kbd>F10</kbd></kbd> - as recommended by MDN https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/kbd#usage_notes
      * Recommend do NOT use nested - tricky to handle well in a portable way across different viewers (e.g. a web desktop browser versus eink ebook reader)
