# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/MAARYOM/PREVIEW-CARD)
- Live Site URL: [Live Demo](https://maaryom.github.io/PREVIEW-CARD/)

## My process

### Built with

- Semantic HTML5 markup
- SCSS / CSS custom properties
- Flexbox
- BEM methodology
- Local variable font (`@font-face`)
- Mobile-first workflow

### What I learned

While working on this project, I practiced connecting a local variable font using `@font-face`, building responsive card layouts without fixed heights using `box-sizing: border-box`, and creating hard offset shadows with `box-shadow`. I also implemented interactive `:hover` and `:focus-visible` states using SCSS nesting and worked with relative `rem` units.

```html
<a class="account-link" href="#">
  <div class="account__img">
    <img src="assets/images/image-avatar.webp" alt="Greg Hooper" />
  </div>
  <span class="account__name">Greg Hooper</span>
</a>
```

```scss
@font-face {
  font-family: "Figtree";
  src: url("../fonts/Figtree-VariableFont_wght.ttf") format("truetype");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

.container {
  box-sizing: border-box;
  max-width: 24rem;
  width: 100%;
  padding: 1.5rem;
  border-radius: 20px;
  background-color: white;
  border: 1px solid hsl(0, 0%, 7%);
  box-shadow: 0.5rem 0.5rem 0 hsl(0, 0%, 7%);
}

a {
  text-decoration: none;
  color: hsl(0, 0%, 7%);

  &:hover,
  &:focus-visible {
    color: hsl(47, 88%, 63%);
  }
}
```

### Continued development

In future challenges, I want to continue practicing CSS Grid for more complex multi-column layouts, deepen my understanding of accessibility (`focus-visible` and ARIA attributes), and keep writing clean, scalable SCSS using BEM.

### Useful resources

- [Frontend Mentor Style Guide](https://www.frontendmentor.io) - Helped with exact HSL color values, typography weights (`500` and `800`), and layout spacing.
- [MDN Web Docs - @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) - Helpful reference for linking local variable fonts in CSS/SCSS.

### AI Collaboration

- **Tools used:** AI coding assistant.
- **How it was used:** Debugging relative file paths for local fonts in SCSS, structuring Flexbox alignment for the author block, understanding `box-shadow` syntax and `box-sizing: border-box`, and generating the project documentation.
- **What worked well:** Step-by-step explanations of CSS properties and SCSS nesting rules while writing the code independently.

## Author

- Frontend Mentor - [@MAARYOH](https://www.frontendmentor.io/profile/MAARYOH)
- GitHub - [@MAARYOM](https://github.com/MAARYOM)
