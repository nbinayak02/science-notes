# Science Notes

A simple static website for organizing Class 9 and Class 10 science teaching notes.

## Folder structure

```
science-notes/
├── index.html
├── assets/
│   └── css/style.css
├── class-9/
│   ├── index.html
│   ├── physics/
│   ├── chemistry/
│   └── biology/
└── class-10/
    ├── index.html
    ├── physics/
    ├── chemistry/
    └── biology/
```

## Adding a note

1. Open the appropriate class and subject folder.
2. Add your HTML note, for example `class-9/physics/motion.html`.
3. Edit that subject's `index.html` and add a link inside the notes section:

```html
<div class="note-list">
  <a class="note-item" href="motion.html">
    <span>Motion</span><span>OPEN NOTE ↗</span>
  </a>
</div>
```

Keep images, stylesheets, and other assets used by a note in that subject folder (or a subfolder inside it). Use relative paths when linking assets.

## Hosting with GitHub Pages

1. Open the repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

The site uses plain HTML and CSS; no build step is required.
