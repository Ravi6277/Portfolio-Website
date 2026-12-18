# Ravi Ranjan — Portfolio Website

An immersive, responsive personal portfolio for Ravi Ranjan, a B.Tech Computer Science student focused on front-end development, UI/UX design, embedded IoT systems, and visual storytelling.

The site is intentionally lightweight: it is built with semantic HTML, embedded CSS, and vanilla JavaScript, so it can be opened locally or deployed to any static hosting provider without a build pipeline.

## Highlights

- Dark ocean-inspired visual system with glassmorphism panels
- Responsive layout for desktop, tablet, and mobile screens
- Animated particle canvas, waves, loading state, scroll progress, and card tilt effects
- Sections for about, skills, experience, projects/hackathons, and contact
- Local avatar asset with Google Fonts loaded from the web
- No framework, package manager, or server required

## Quick start

### Option 1: Open locally

Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/Ravi6277/Portfolio-Website.git
cd Portfolio-Website
```

Then double-click `index.html` or open it from your browser.

### Option 2: Run a local server

A local server is useful for testing the site in a browser with consistent asset loading:

```bash
python -m http.server 8000
```

Visit [http://localhost:8000](http://localhost:8000).

## Project structure

```text
Portfolio-Website/
├── index.html   # Page markup, styles, and JavaScript
├── avatar.png   # Portfolio avatar used in the hero card
├── LICENSE      # MIT license
└── README.md    # Project documentation
```

## Customization

Most changes can be made directly in `index.html`:

1. Update the page title, hero copy, about text, skills, experience, and projects.
2. Replace `avatar.png` with a new image while keeping the same filename, or update the image path in the hero card.
3. Edit the CSS variables near the top of the file to change the color palette.
4. Replace the placeholder social links in the contact section with real profile URLs.
5. Update the copyright year and contact information in the footer/contact section.

The site currently references Cinzel, Cormorant Garamond, and JetBrains Mono through Google Fonts. For a fully offline deployment, download and self-host those fonts, then update the font-face declarations.

## Deployment

Because this is a static site, it can be deployed directly to:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- Any web server that serves HTML, CSS, JavaScript, and image files

For GitHub Pages, enable Pages in the repository settings and select the branch containing `index.html` as the deployment source.

## Browser support

The experience is designed for current versions of Chrome, Edge, Firefox, and Safari. Some decorative effects—such as `backdrop-filter`, the custom cursor, and canvas animation—may be reduced or unavailable in older browsers. The content remains accessible without those effects.

## Performance notes

- The page has no JavaScript dependencies or build process.
- The particle and connection animation runs on a canvas and may be disabled or simplified if additional low-power support is needed.
- Keep image assets compressed and appropriately sized before replacing `avatar.png`.

## License

The source code is available under the [MIT License](LICENSE). Replace personal content and imagery only when you have the rights to use them.

## Contact

The contact details shown on the website belong to Ravi Ranjan. For updates or collaboration, use the contact links in the live portfolio or open an issue in this repository.
