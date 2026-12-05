# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![Blog preview card](./screenshot.png)

### Links

- Solution URL: [GitHub repo](https://github.com/eslamshaban-dev/blog-preview-card)
- Live Site URL: [Live site](https://eslamshaban-dev.github.io/blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Local fonts with `@font-face`

### What I learned

How to load a local font with `@font-face`. When a font comes as separate
files, each weight needs its own `@font-face` with the same family name:

```css
@font-face {
  font-family: "Figtree";
  src: url("./assets/fonts/static/Figtree-Medium.ttf");
  font-weight: 500;
  font-display: swap;
}

@font-face {
  font-family: "Figtree";
  src: url("./assets/fonts/static/Figtree-ExtraBold.ttf");
  font-weight: 800;
  font-display: swap;
}
```

I also used CSS variables for the colors from the style guide,
so each color is written once and reused everywhere:

```css
:root {
  --yellow: hsl(47, 88%, 63%);
  --gray-500: hsl(0, 0%, 42%);
  --gray-950: hsl(0, 0%, 7%);
}
```

### Continued development

I want to get better at sizing elements: knowing when to use `width`,
`max-width` or `min-width`, and taking exact sizes from the design.

### AI Collaboration

I built the first version myself. Then I used Claude to review it.
It explained the problems in my code and wrote some of the fixes,
like the sizes, spacing and class names. I applied them and made sure
I understood each change.

## Author

- GitHub - [eslamshaban-dev](https://github.com/eslamshaban-dev)
- LinkedIn - [Eslam Shaban](https://www.linkedin.com/in/eslamshaban-dev)
