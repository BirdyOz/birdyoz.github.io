# Attribution Maker project notes

This document is the project-local maintenance record for the browser-hosted
Attribution Maker helper. The implementation is split between
`attribution_maker.html`, `attribution_maker.js`, and bookmarklet sources in
`attribution_maker_bookmarket.js` plus the bookmarklet embedded in the HTML.

## Current implementation

- The page loads `attribution_maker.js?v=20260721`; the script declares the same
  `ATTRIBUTION_MAKER_VERSION` and logs the executed script URL at startup.
- The 21 July 2026 provider-initialisation fix replaced the late-assigned
  `String.prototype.slugify` extension with a function declaration. This avoids
  synchronous providers reaching slug generation before the old assignment had
  executed.
- Supported provider branches currently cover Unsplash, Pixabay, Pexels,
  Openverse, Wikimedia Commons, Shutterstock, YouTube, and Flickr CC.
- Preferences and image history are stored in browser `localStorage` under
  `Attribution-Maker-Prefs` and `Attribution-Maker-History`. History is capped
  for the normal display, while the experimental image views use a larger
  filtered subset.
- Generated image snippets now put recovery metadata on the image element as
  `data-gb-*` attributes. The stored fields are a provider/id key, creator and
  creator URL, licence and licence URL, reproduction date, and source URL.
  History entries also retain the same metadata object.
- Dates are generated as local calendar dates in `YYYY-MM-DD` form and rendered
  for readers with a `<time datetime="...">` element. Attribute values are
  escaped before insertion into generated HTML.
- Openverse attribution is collected by the bookmarklet from the current page
  because the hosted helper cannot rely on a direct API call from its deployment
  context. The helper then consumes the metadata through URL parameters and
  includes the original source in the displayed attribution where available.

## Release and troubleshooting procedure

When publishing a changed page script:

1. Change the script version constant and the HTML `?v=` cache-buster together.
2. Publish the HTML and JavaScript as one change.
3. Reload the published page and check the browser console for both the version
   and the requested script URL.
4. If stale behaviour remains, hard-reload and inspect the deployed HTML for the
   new query value.
5. Reinstall the bookmarklet only if its own target URL, parameters, or
   provider-page extraction logic changed; a page-script cache-buster alone does
   not require reinstalling it.

## Verification record

Reviewed against the clean working tree and commits `13122f9` and `22a928e` on
2026-09-24. Static checks completed:

- `node --check attribution_maker.js` passed.
- The HTML loader and JavaScript version identifiers were confirmed to match.
- The metadata helper, attribute escaping, ISO date formatting, provider
  fallback slugification, localStorage history write, and all snippet call
  sites were inspected.
- The release-versioning and provider-initialisation behaviour is documented in
  the reusable frontend knowledge note.

No browser, provider API, bookmarklet execution, deployed-page, clipboard,
canvas-download, or Moodle rendering test was run in this review. API responses,
provider DOM layouts, CORS behaviour, and browser cache behaviour therefore
remain environment-sensitive.

## Open issues and uncertainties

- `attribution_maker_bookmarket.js` and the bookmarklet embedded in
  `attribution_maker.html` contain different generations of Openverse extraction
  logic. Treat the embedded bookmarklet as the user-facing path until they are
  deliberately synchronised and tested together.
- The provider model mixes `licenceurl` with `licenceUrl` in some branches.
  Recovery metadata reads `licenceurl`, so Shutterstock and YouTube metadata
  need a provider-by-provider browser test or a follow-up normalization fix.
- Openverse extraction depends on page labels, link hosts, metadata, and image
  selection heuristics. It is not verified against a current representative set
  of Openverse layouts in this review.
- The repository contains client/API integration code, but this document does
  not reproduce keys, raw provider payloads, personal contact details, or live
  production identifiers. Keep those out of project notes and all promoted KB
  notes.
