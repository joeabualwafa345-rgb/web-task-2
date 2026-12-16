# Quantum Computers Listicle

A responsive listicle web page about four types of quantum computers, built with plain HTML and CSS (no JavaScript).
Created for the Web Programming lab manual, Assignment 1.

## Project structure

```
listicle/
├── listicle.html
├── css/
│   └── listicle-style.css
└── images/
    ├── header.jpg
    ├── vrk.png
    ├── superconducting.jpg
    ├── trapped-ion.jpg
    ├── photonic.jpg
    └── annealing.jpg
```

## Run locally

Open `listicle.html` in any browser. An internet connection is needed to load the Google Fonts
(Roboto Slab and Source Sans Pro); fallback fonts (`serif` and `sans-serif`) are used otherwise.

## Notes

- The images in `images/` are generated placeholders. Replace them with your own photos using the same file names.
- Header: 500px high background image with a `rgba(0, 0, 0, .3)` overlay.
- Content column: 66.67% of the page width, with list numbers written in the HTML (no `<ol>`).
- `display: flex` is used to center the page title inside the header.
