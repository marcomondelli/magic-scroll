# iPhone Pro – Animated Landing Page

A product-style landing page inspired by the iPhone Pro presentation, with scroll-based animations built in JavaScript (GSAP + ScrollTrigger).

## Contents

- **Hero** with intro video and “Oh. So. Pro” title
- **Text section** with highlights that animate on scroll
- **Model comparison** (Pro 6.1" and Pro Max 6.7") with entrance animations
- **Color configurator** (Sierra Blue, Silver, Gold, Graphite) with gallery and close-up views
- **Video scroll** with video scrub tied to scroll and info copy
- **Camera section** with portrait and video inside an iPhone frame

## Tech Stack

- **HTML5** – structure and semantics
- **CSS3** – layout, styling, responsive
- **JavaScript** – logic and interactions
- **GSAP 3.8** + **ScrollTrigger** – timelines and scroll-driven animations (pin, scrub, parallax)

## How to Run

The project is static with no build step. You can:

1. **Open the file directly**  
   Open `index.html` in your browser (some videos may have limitations over `file://`).

2. **Use a local server** (recommended for video and CORS):
   ```bash
   # With Python 3
   python3 -m http.server 8000

   # With Node.js (npx)
   npx serve .
   ```
   Then go to `http://localhost:8000`.

## Project Structure

```
├── index.html      # Main page
├── style.css       # Global and section styles
├── app.js          # GSAP and ScrollTrigger animations
├── images/         # Images, SVGs, and videos (hero, smoke, product, camera)
└── README.md
```

## Requirements

- Modern browser (Chrome, Firefox, Safari, Edge)
- Internet connection for Google Fonts (Poppins) and GSAP CDN

## Notes

- Fonts are loaded from Google Fonts.
- GSAP and ScrollTrigger are loaded from cdnjs.
- Videos in `images/` (`.mov`, `.mp4`) are part of the layout; for large repositories consider [Git LFS](https://git-lfs.com/) for media files.

## License

Educational / demo project.
