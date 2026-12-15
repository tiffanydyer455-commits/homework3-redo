README.md
Markdown
# Homework 3: Responsive Layout

A responsive web layout built with HTML5, CSS Flexbox, CSS Grid, and media queries to adapt across mobile, tablet, and desktop viewports.

## Assignment Overview
- **Course Module:** Responsive Design with Flexbox & Grid
- **Layout Tools:** Flexbox for header and navigation alignment; CSS Grid for responsive multi-column cards
- **Breakpoints:** `@media (min-width: 768px)` and `@media (min-width: 1200px)`
- **Tested Viewports:** `320px` (mobile), `768px` (tablet), and `1200px` (desktop)

## Project Structure
- `index.html` — Semantic page structure with header navigation, hero section, card grid, and viewport notes
- `styles.css` — Mobile-first stylesheet using Flexbox, CSS Grid, and overflow/overlap safeguards
- `README.md` — Project summary, layout details, and local setup instructions

## Local Preview & Viewport Testing
1. Open `index.html` in a web browser or serve the folder using a local static server.
2. Open browser Developer Tools and toggle device/responsive mode.
3. Check `320px`, `768px`, and `1200px` widths to confirm:
   - No horizontal scrollbar (`document.documentElement.scrollWidth <= window.innerWidth`)
   - No overlapping text, cards, or navigation links
   - Visible layout transitions at `768px` and `1200px`
