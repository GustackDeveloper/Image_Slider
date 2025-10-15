# Image Slider

An elegant, responsive image slider built with vanilla HTML, CSS, and JavaScript. It features auto‑play, manual navigation with arrow buttons, synchronized thumbnails, and smooth content animations. Ideal for showcasing destinations, products, or any visual gallery.

## Features

- Auto‑play with a 5‑second interval and smart reset after user interaction
- Previous/Next navigation buttons
- Clickable, synchronized thumbnails (active slide highlighting)
- Smooth fade/translate animations for slide content
- Responsive layout; thumbnails scroll into view when needed
- Simple, dependency‑free implementation

## Tech Stack

- HTML5 for structure
- CSS3 for layout, responsiveness, and animations
- JavaScript (DOM events and class toggling) for interactivity

## Getting Started

1. Clone or download this folder.
2. Open `index.html` directly in your browser.
   - Optional: run a local server for best results:
     - Python: `python3 -m http.server` then visit `http://localhost:8000/`
     - VS Code Live Server or any static server also works.

## Project Structure

```
slider-main/
├── index.html       # Markup for header, slider, arrows, and thumbnails
├── style.css        # Styles, layout, and animations
├── app.js           # Slider logic and interactions
└── images/          # Gallery images and logo
```

## How It Works

- The slider tracks the current slide via `itemActive`.
- Arrow buttons change `itemActive` and call `showSlider()`.
- `showSlider()`:
  - Removes `.active` from the previous slide and thumbnail
  - Adds `.active` to the new slide and thumbnail
  - Calls `setPositionThumbnail()` to keep the active thumbnail visible
  - Resets the auto‑play interval to maintain a responsive feel
- Thumbnails are clickable; selecting one updates `itemActive` and the displayed slide.

## Customization

- Add or remove slides by editing the `.list .item` blocks in `index.html` and mirror them in `.thumbnail .item`.
- Update text within `.content` for title and description.
- Adjust the auto‑play interval in `app.js` (default: 5000 ms).
- Tweak animations or layout in `style.css` (`@keyframes showContent`, `.thumbnail`, `.arrows`, etc.).

## Accessibility & UX Notes

- Button labels use simple `<` and `>` characters. Consider adding `aria-label` attributes to improve screen reader support.
- Keyboard navigation (e.g., arrow keys) is not implemented by default but can be added easily with `keydown` listeners.

## Browser Support

Works in modern evergreen browsers. Uses standard DOM APIs and CSS animations without external dependencies.

## Credits

The sample content highlights landmarks and locations. Replace images and text with your own assets as needed.