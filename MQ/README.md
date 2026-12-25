# 📱 CSS Media Queries Practice
 
> Hands-on examples of responsive web design using CSS media queries.
 
## 📖 About
 
This repository shows how a layout changes with screen width, orientation and media type. It includes a basic media query demo and travel landing pages built with different responsive approaches.
 
## 📚 Projects
 
| Project | What it covers | Breakpoints | Open |
|---|---|---|:---:|
| Media query basics | Range syntax, orientation, print, combined conditions | `400px`, `768px` (print) | [View](./index.html) |
| Base example | Travel landing page without media queries | None | [View](./example/index.html) |
| Min-width project | WanderWorld travel page, mobile-first | `576px`, `668px`, `998px`, `1200px`, `1400px` | [View](./minwidth%20project/index.html) |
| Max-width project | VoyageX luxury travel page, desktop-first | `1200px`, `998px`, `668px`, `576px` | [View](./maxwidth%20project/index.html) |
 
## 🔍 Syntax Used
 
```css
/* Range syntax */
@media (width <= 400px) { }
 
/* Mobile-first: styles apply from this width up */
@media (min-width: 576px) { }
 
/* Desktop-first: styles apply up to this width */
@media (max-width: 998px) { }
 
/* Orientation */
@media (orientation: landscape) { }
 
/* Media type with a condition */
@media print and (max-width: 768px) { }
```
 
The basics stylesheet also keeps commented-out `min-width`, `max-width` and combined examples to try.
 
## 📂 Folder Structure
 
```text
MQ/
├── example/
│   ├── index.html
│   └── style.css
├── maxwidth project/
│   ├── index.html
│   └── style.css
├── minwidth project/
│   ├── index.html
│   └── style.css
├── index.html
├── style.css
└── README.md
```
 
## 🛠️ Technologies Used
 
- **HTML5** for page structure
- **CSS3** for media queries, Flexbox, Grid, custom properties and animations
- **Google Fonts** (Cormorant Garamond and Outfit) in the VoyageX project
 
## 🚀 Getting Started
 
1. Download or clone the repository.
2. Open any project's `index.html` in a browser.
3. Resize the window, or use the browser's device toolbar (`F12`), to see the layout change.
 
No installation is needed. External images and fonts need an internet connection.
 
## 🎯 Learning Objectives
 
- Understand media query syntax.
- Compare mobile-first and desktop-first design.
- Choose breakpoints for phones, tablets and desktops.
- Adapt layouts using Flexbox and Grid.
 