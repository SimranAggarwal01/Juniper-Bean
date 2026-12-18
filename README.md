# Juniper & Bean Café Website

A responsive website concept for **Juniper & Bean**, a neighbourhood café built around thoughtful coffee, fresh bakes, and a welcoming place to pause.

## Project details

- **Created by:** Simran Aggarwal
- **Roll number:** 2610992192
- **Project type:** Café website

## About the website

The website introduces the café and its menu in a warm, calm style. Its cream background, deep green text, and coffee-coloured accents help create a consistent look across the pages.

## Pages

- **Home:** Café introduction, rotating hero photos, and featured items.
- **Menu:** Coffee and bakery items with descriptions and prices.
- **Our Story:** The café’s idea, values, and atmosphere.
- **Events:** Sample café events and gatherings.

## Features

- A four-photo hero slideshow on the home page.
- Responsive layouts for desktop, tablet, and phone screens.
- Menu cards and event cards.

## Technologies used

- **HTML5** for the pages and content.
- **CSS3** in an external stylesheet for layout, colours, responsive design, and visual effects.
- **Google Fonts** for the typography.
- **CSS animations and transitions** for the slideshow and hover effects.

The visual effects in this version are made with CSS; Java is not used.

## CSS features and why they are used

These are standard intermediate CSS techniques. They may look advanced at first, but each one helps solve a specific design problem.

| CSS feature | Why it is used |
|---|---|
| **CSS Grid** | Arranges menu and event cards in columns, then adapts them for smaller screens. |
| **Flexbox** | Aligns items in the header, navigation, and other horizontal layouts. |
| **`@keyframes` and `animation-delay`** | Fade the four hero photos in sequence to create the slideshow. |
| **`transition`, `transform`, and `cubic-bezier()`** | Make hover effects and movement feel smoother. `cubic-bezier()` adjusts how the movement speeds up and slows down. |
| **`clamp()`, `min()`, and `calc()`** | Let sizes change with the screen while keeping text and sections within useful limits. |
| **Media queries (`@media`)** | Adjust the layout for tablet and phone screen widths. |
| **`prefers-reduced-motion`** | Reduces motion for visitors whose device is set to limit animation. |
| **Pseudo-elements such as `::after`** | Add decorative details, such as the underline beneath a navigation link. |
| **Positioning and `z-index`** | Layer the hero photo, dark overlay, and text so the text stays readable. |

## How to view the website

1. Download or clone the project.
2. Keep the HTML files, CSS file, and image assets in their expected folders.
3. Open `index.html` in a browser. You can also use Visual Studio Code with the Live Server extension.

## Image path note

The seasonal image rule in the stylesheet uses `url("seasonal-drink.jpg")`. That means the image should be beside the CSS file. If it is inside an `images` folder, change the path to `url("images/seasonal-drink.jpg")`.
- Hover effects and smooth transitions.
- An FAQ section and seasonal feature.
- Navigation links between pages.
