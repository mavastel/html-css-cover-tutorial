# Day 01 — Portfolio

A responsive personal portfolio for **Sıla Nur Karagülle**, created as a hands-on learning project. It uses semantic HTML, plain CSS generated from Sass, and a small amount of vanilla JavaScript for the mobile navigation.

> The listed topics are areas of interest and learning. The project examples are practice exercises, not client work. The contact form performs browser-side validation only and does not send messages.

## Preview

Open `index.html` in a browser after building the stylesheet. The page includes a responsive navigation, introduction, about section, learning areas, practice projects, and a validated demo contact form. A real screenshot GIF is not included in this starter project.

## Requirements

- Node.js and npm
- A modern browser

## Install and run

```bash
npm install
npm run sass:build
```

Open `index.html` directly, or run a local static server such as:

```bash
npx serve .
```

Keep Sass compiling while you edit:

```bash
npm run sass:watch
```

The source files live in `scss/`; `css/style.css` is included so the page works immediately. In this restricted environment the Sass compiler could not be downloaded, so that CSS is a hand-authored browser-ready fallback based on the SCSS design. After `npm install` succeeds, run `npm run sass:build` to replace it with Sass output. Edit the `scss/` files for source changes.

## Technologies

- HTML5 semantic elements and native form validation
- CSS3: Flexbox, Grid, transforms, transitions, keyframes, gradients, shadows, rounded corners, and media queries
- Sass/SCSS modules with `@use`, variables, nesting, mixins, functions, control directives, and `@extend`
- Vanilla JavaScript for the accessible mobile menu
- Inline SVG icons and an SVG favicon

No React, Bootstrap, or other UI framework is used. Google Fonts are loaded online; system sans-serif fallbacks remain available offline.

## Git workflow

```bash
git init
git status
git add .
git commit -m "Build day 01 portfolio learning project"
```

`git init` creates a local repository, `git status` shows changed files, `git add .` stages them, and `git commit` saves a local snapshot. To publish to GitHub, create a remote repository, then add its URL with `git remote add origin <repository-url>` and push with `git push -u origin main`. Review the files and remote destination before publishing; this project has not been uploaded.
