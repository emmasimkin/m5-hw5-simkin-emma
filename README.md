# Assignment 5: Audit a Website for Accessibility

## Background
In this assignment, I audited a website for accessibility issues and fixed them using semantic HTML and CSS adjustments. The goal was to make the website fully accessible while preserving its original design and content.

## Changes Made

### 1. Contrast
- Adjusted text colors for better contrast:
  - Body text changed from `#999` → `#333`
  - Navigation links changed from `#555` → `#fff`
  - Footer text changed from `#555` → `#fff`
  - Hero heading text changed from `lightpink` → `#ffe6f0` with a text-shadow for readability over the background image

### 2. Heading Order
- Added `role="heading"` and `aria-level="2"` to `<h3>` headings under the hero `<h1>` to ensure sequential heading structure for screen readers:
  - `<h3 role="heading" aria-level="2">About Me</h3>`
  - `<h3 role="heading" aria-level="2">Reach Out for a Quote Today</h3>`

### 3. Semantic HTML
- Preserved all original content.
- Ensured all headings, links, and forms follow semantic HTML best practices.

## Testing
- Audited the site using Lighthouse in Chrome DevTools.
- Accessibility score: 100%
- Verified the site still maintains original styling, images, and layout.

## Deployment
- The site is deployed to GitHub Pages at:  
  `https://<emmasimkin>.github.io/m5-hw5-simkin-emma/`

## Notes
- No major stumbling blocks besides initially fixing contrast issues.
- Ensured images (`mountains.jpg`, `topography.svg`) and CSS (`style.css`) paths were correct for proper rendering.
