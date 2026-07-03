# Standard Shelf

A Pillcrow shelf manifest pointing at 64 public domain classics, each linked
directly to its Standard Ebooks edition. Nothing here is rehosted: every
`file` URL points straight at standardebooks.org, and the app downloads the
book only when a reader taps GET.

## What is in shelf.json

`shelf.json` is a single manifest in Pillcrow's shelf format (v1):

- `pillcrowShelf: 1` marks it as a shelf link.
- `name`, `home`, `about` describe the shelf itself.
- `books[]` is the catalog: `id`, `title`, `author`, `words` (an honest word
  count, scraped from each book's Standard Ebooks page), and `file` (the
  direct https download link).

Every `file` URL carries a `?source=download` query string. This is not
tracking added by Pillcrow, it is required. Standard Ebooks' bare download
link serves an HTML "your download has started" interstitial page (with a
meta-refresh that browsers follow automatically); a plain HTTP client never
executes that redirect, so it would fetch the interstitial page's HTML
instead of the actual epub. Appending `?source=download` goes straight to the
real file. This was confirmed for every book below: the interstitial URL
returns `content-type: application/xhtml+xml` and a few KB of HTML, while the
`?source=download` URL returns `content-type: application/epub+zip` with the
correct file size and zip magic bytes.

## Licensing

Standard Ebooks produces new, carefully typeset editions of books whose
underlying text is in the US public domain (source text mostly from Project
Gutenberg, re-transcribed and corrected). Standard Ebooks' own editions are
released into the public domain as well, see
https://standardebooks.org/help/about for their licensing statement. Pillcrow
never rehosts these files; the shelf only ever links to standardebooks.org,
and every download the app makes is a direct fetch of that link, with no
identifiers added.

## Validation performed

All 64 `file` URLs were checked with a real HTTP request (not just a page
fetch): status 200, `content-type: application/epub+zip`, and the correct
zip (`PK`) magic bytes at the start of the response body. The manifest was
also run through Pillcrow's own `parse()` (`src/shared/shelf.ts`) and comes
back with all 64 books intact, nothing was dropped by the sanitizer.

## Hosting this shelf

1. Push this directory (or just `shelf.json`) to a GitHub repo, for example
   `github.com/<you>/pillcrow-shelf`.
2. The shelf link is the raw file URL:
   `https://raw.githubusercontent.com/<you>/pillcrow-shelf/main/shelf.json`
3. In Pillcrow: Settings, then Sources, then Add a source, then paste that
   link.

Any static https host works the same way (a GitHub Pages URL, a plain file
on any web server, and so on) as long as it serves the raw JSON.
