# Jongman Lee

Personal website — background, publications, and projects.

The site is a single static page (`index.html`) with no build step.
Printing it (or the **Print CV** button) produces a one-page A4 CV with links spelled out.

## Editing

- **Profile links**: edit the `profileLinks` object near the bottom of `index.html`
  (Google Scholar, LinkedIn, email, and one extra link). Blank values are hidden.
- **Photo**: save a portrait (about 3:4) as `photo.jpg` next to `index.html`. It is hidden until the file exists.
- **Sections**: Education, Experience, Projects and Publications each have an entry
  format in an HTML comment. Keep the total short enough to print on one page.

## Publishing with GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → select the branch and `/ (root)`.
