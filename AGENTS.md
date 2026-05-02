## Cursor Cloud specific instructions

This is a static HTML website (single `index.html` file with inline CSS/JS and co-located images). There is no build system, package manager, or backend service.

### Running the dev server

Serve the site locally with Python's built-in HTTP server:

```
python3 -m http.server 8000 --directory /workspace
```

Then open `http://localhost:8000/` in a browser.

### Notes

- The only external dependency is Font Awesome, loaded from the `cdnjs.cloudflare.com` CDN. An internet connection is required for icons to render.
- Some product card `onclick` handlers contain hardcoded `file:///` paths from original Windows development; these links won't work in a deployed/cloud environment.
- There are no lint checks, automated tests, or build steps in this repository.
