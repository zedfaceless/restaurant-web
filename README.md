# OSTERIA — Fine Italian Dining

A single-page restaurant site: menu presentation, gallery, events and a
reservation flow, with an editorial typographic treatment.

**Live:** https://restaurant-design-lime.vercel.app

## Stack

Hand-written HTML and CSS with a small amount of vanilla JavaScript for the
navigation and menu filtering. No build step, no dependencies — open
`index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Structure

```
index.html          the entire site
images/burrata.jpg  self-hosted menu photography
favicon.svg
```

## Notes on imagery

Most photography is hotlinked from Unsplash. That is fine for a design
demo but it does rot — one image 404'd when the upstream photo was removed,
and its replacement is now committed under `images/` instead. Anything that
needs to stay up long-term should be self-hosted the same way.
