# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a static HTML academic portfolio website for Professor Maike Sonnewald at UC Davis, showcasing research in computational climate science, ocean modeling, and physics-informed machine learning. The site uses the Helios template from HTML5 UP.

## Site Structure

### Main Pages
- `index.html` - Homepage with research overview, "In the News" carousel, and research areas
- `about.html` - About page with biographical information
- `research.html` - Detailed research descriptions
- `publications.html` - Publications and talks listing
- `contact.html` - Contact information

### Key Directories
- `content/` - All content assets including images, PDFs (CV), logos, and media
- `assets/css/` - Stylesheets (main.css, noscript.css)
- `assets/js/` - JavaScript files (jQuery, scrolling, navigation libraries)
- `assets/sass/` - SASS source files for CSS
- `assets/webfonts/` - Font files
- `images/` - Additional image assets

## Site Architecture

### Navigation Structure
All pages share a common navigation bar with links to:
- Home (index.html)
- About (about.html)
- Research (research.html)
- Publications (publications.html)
- CV dropdown with Long (content/CV_sonnewald.pdf) and Short options

### Template System
The site uses the Helios template which includes:
- Responsive design with breakpoints for mobile/desktop
- jQuery-based navigation (dropotron for dropdowns)
- Scrolling effects (scrolly, scrollex)
- Carousel component for "In the News" section on homepage

### Key Sections on Homepage
1. **Header** - Name, institution, hero image
2. **Main intro** - Research overview with featured image
3. **Research Areas** - Three-column layout highlighting:
   - Physics-Informed AI for Ocean & Climate
   - Data-Driven Earth System Understanding
   - Prediction & Resilience Applications
4. **Quote section** - Featured quote about machine learning
5. **"In the News" carousel** - Media coverage and publications
6. **Footer** - Contact info and social links (GitHub, Instagram)

## Development Commands

This is a static site with no build system. To develop:

```bash
# View the site locally - open any HTML file in a browser
open index.html

# Or use a simple HTTP server for better testing
python3 -m http.server 8000
# Then visit http://localhost:8000
```

## Content Management

### Adding Research Links
Research areas are in the three-column section on index.html (lines ~102-156). Each article contains:
- Featured image
- Title/header
- Description paragraph
- List of related links (articles, GitHub repos)

### Updating "In the News"
The carousel section (lines ~182-282 in index.html) contains article cards. Each article has:
- Featured image (from content/ directory)
- Linked header with title
- Description text

### Adding Content Assets
- Place images in `content/` directory
- Reference with relative path: `content/filename.jpg`
- Common formats: JPG for photos, PNG for logos/graphics, GIF for animations

### External Links
The site extensively links to:
- Research group site: https://compclimate.github.io/ccog.github.io/
- GitHub repositories (NEMI, SAGE, THOR projects)
- Publications in journals (Science Advances, Nature, AGU, etc.)
- Media coverage articles

## Important Notes

- All HTML files use CRLF line terminators
- Long lines are common (especially in index.html) due to inline content
- The site is hosted via GitHub Pages (CNAME file present)
- Custom domain: configured in CNAME
- Template license: CCA 3.0 from HTML5 UP

## Styling Conventions

- Custom button styles use class `mybutton` (e.g., line 29 in index.html)
- Navigation styling uses inline styles with rgba colors for transparency
- Image links use class `image featured` for consistent formatting
- Icons use Font Awesome classes (e.g., `icon brands fa-github`)
