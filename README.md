# Frontend Mentor - QR code component solution

This is my solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H).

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

Build out a QR code component card that looks as close as possible to the provided design. The card should be responsive, centered on the page, and match the specified colors, typography, and spacing from the design.

### Screenshot

![QR Code Component screenshot](./mypreview.png)

### Links

- Solution URL: [https://github.com/AniketJha07/qr-code-component-main](https://github.com/AniketJha07/qr-code-component-main)
- Live Site URL: [https://aniketjha07.github.io/qr-code-component-main/](https://aniketjha07.github.io/qr-code-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox for centering the card
- Responsive design with percentage-based widths
- Google Fonts (Outfit)

### What I learned

While building this project, I practiced:

- Centering a card both vertically and horizontally using Flexbox
- Making images responsive with `width: 100%`
- Using `max-width` to limit card size on larger screens
- Working with custom colors using HSL values
- Applying border-radius for rounded corners
- Adding hover states with box-shadow transitions

The hardest part for me was getting the card perfectly centered on the page. Flexbox finally made it click, and I'm proud I stuck with it. If I built this again, I'd use CSS variables for the colors so they're easier to change in one place instead of repeating them throughout the CSS.

```css
.card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: hsl(0, 0%, 100%);
  border-radius: 1rem;
  padding: 0.8rem;
  width: 90%;
  max-width: 320px;
  box-shadow: 0 8px 10px -4px hsl(218, 44%, 22%, 0.1);
}
```

### Continued development

In future projects, I want to continue improving my skills with:

- CSS Grid for more complex layouts
- CSS custom properties (variables) for easier theming
- Mobile-first responsive design patterns

## Author

- Frontend Mentor - [@AniketJha07](https://www.frontendmentor.io/profile/AniketJha07)
- GitHub - [@AniketJha07](https://github.com/AniketJha07)
