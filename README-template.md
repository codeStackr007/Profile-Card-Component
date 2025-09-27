# Frontend Mentor - Profile card component solution

This is a solution to the [Profile card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/profile-card-component-cfArpWshJ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Build out the profile card component to match the provided designs and ensure it works across different screen sizes.

### Screenshot

![Profile Card Component Desktop](design/desktop-design.jpg)
![Profile Card Component Mobile](design/mobile-design.jpg)

### Links

- Solution URL: [Frontend Mentor Solution](https://www.frontendmentor.io/solutions/profile-card-component-peach-two)
- Live Site URL: [https://four-card-feature-section-peach-two.vercel.app/](https://four-card-feature-section-peach-two.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox for layout and centering
- CSS background positioning with multiple images
- Mobile-first responsive design workflow
- BEM naming methodology

### What I learned

This project taught me several important CSS concepts that I struggled with initially:

**Background Image Positioning**: Understanding how to position multiple background images using the shorthand syntax was challenging. I learned the importance of the forward slash separator for size values:

```css
background: url("../images/bg-pattern-top.svg") top -400px left -200px / 880px
    no-repeat, url("../images/bg-pattern-bottom.svg") bottom -300px
    right -200px / 880px no-repeat, var(--Blue-600);
```

**Overlapping Profile Image**: Creating the overlapping profile image effect required understanding absolute positioning within a relative container:

```css
.card__profile-image {
  display: flex;
  justify-content: center;
  position: relative;
}

.card__profile-image img {
  border-radius: 50%;
  border: 7px solid #fff;
  position: absolute;
  top: 10px;
}
```

**Border Radius with Overflow**: I learned that to maintain clean rounded corners on a card with background images, you need `overflow: hidden`:

```css
.card {
  border-radius: 15px;
  overflow: hidden;
}
```

**Responsive Background Scaling**: Different screen sizes needed proportionally scaled background patterns. I implemented a logical progression: 440px (mobile) → 540px (tablet) → 880px (desktop).

**HTML Semantic Structure**: I struggled a bit with naming conventions initially but learned to use BEM methodology (which I already know) for clear, maintainable class names like `card__user-info`, `card__stat-number`, and `card__stat-label`.

### Continued development

Areas I want to continue focusing on in future projects:

- **CSS Grid**: While I used flexbox successfully here, I want to explore CSS Grid for more complex layouts
- **Advanced CSS Animations**: Adding subtle hover effects and transitions to make components more interactive
- **CSS Custom Properties**: Better organization of design tokens for larger projects
- **Responsive Design Patterns**: Understanding when to use different responsive strategies beyond media queries

The biggest lesson was learning to balance perfectionism with progress. I spent considerable time fine-tuning background image positions, but realized that functional, well-structured code is more valuable than pixel-perfect positioning details that users won't notice.

## Author

- Frontend Mentor - [@codeStackr007](https://www.frontendmentor.io/profile/codeStackr007)
- GitHub - [John Prosper](https://github.com/codeStackr007)
