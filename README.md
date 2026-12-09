# Science Notes

A static classroom website for organizing Class 9 and Class 10 science teaching notes.

## Project structure

Notes are organized by **class → subject → chapter**. Each chapter has its own folder. The chapter folder contains an `index.html` landing page and the HTML notes belonging to that chapter.

```
science-notes/
├── index.html
├── assets/
│   └── css/style.css
├── class-9/
│   ├── index.html
│   ├── biology/
│   │   ├── index.html
│   │   ├── life-cycle-of-mushroom/
│   │   │   ├── index.html
│   │   │   └── life-cycle-of-mushroom.html
│   │   └── evolution/
│   │       ├── index.html
│   │       ├── evolution.html
│   │       ├── theory-of-evolution-lamarckism.html
│   │       └── evidence-for-evolution.html
│   ├── chemistry/
│   └── physics/
└── class-10/
    ├── index.html
    ├── biology/
    │   ├── index.html
    │   ├── life-cycle-of-honeybees/
    │   │   ├── index.html
    │   │   ├── introduction.html
    │   │   └── types-of-honey-bees.html
    │   ├── classification-of-living-organisms/
    │   │   ├── index.html
    │   │   ├── kingdom-plantae.html
    │   │   ├── kingdom-animalia.html
    │   │   └── gymnosperms-and-angiosperms.html
    │   └── animalia/
    │       ├── index.html
    │       ├── animal-phyla.html
    │       ├── phylum-nemathelminths-and-annelida.html
    │       └── subphylum-vertebrata.html
    ├── chemistry/
    └── physics/
        └── electricity-and-magnetism/
```

## Adding a new chapter

1. Open the appropriate class and subject folder.
2. Create a folder for the chapter, using a short lowercase name with hyphens, such as `motion-and-force/`.
3. Put the chapter's HTML notes inside that folder.
4. Create an `index.html` in the chapter folder. This is the chapter landing page: give it the chapter title and link to each note in that chapter.
5. Add one chapter card to the subject's `index.html`, linking to the new chapter folder's `index.html`.

Keep a chapter's supporting files and images inside its chapter folder where possible. Use relative paths for links between files. Shared site styling is in `assets/css/style.css`.

## Hosting with GitHub Pages

1. Open the repository on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

The site uses plain HTML and CSS; no build step is required.
