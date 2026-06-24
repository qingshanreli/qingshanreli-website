# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Corporate website for 新疆青山热力有限公司 (Xinjiang Qingshan Thermal Energy Co., Ltd.), a heating supply and new energy company based in Urumqi, Xinjiang. The site is a pure static website with no build tools, frameworks, or package managers — just HTML, CSS, and vanilla JavaScript.

Deployed on 火山引擎 (Volcengine) Object Storage (TOS) as a static website. Target domain: `qingshanreli.com` (pending ICP filing).

## Local Development

No build step required. To preview locally:

```bash
# Python (preferred)
python -m http.server 8080

# Node.js alternative
npx http-server -p 8080
```

Then open `http://localhost:8080`.

You can also open any `.html` file directly in a browser, but a local server is preferred to avoid path issues.

## Architecture

### File Structure
- **Five HTML pages**: `index.html` (首页), `about.html` (关于我们), `services.html` (业务服务), `news.html` (新闻动态), `contact.html` (联系我们)
- **One CSS file**: `css/style.css` — all styles for all pages
- **One JS file**: `js/main.js` — all interactivity for all pages
- **`images/`** — currently empty; all visual placeholders use emoji characters

### CSS Design System
All design tokens are CSS custom properties defined in `:root` at the top of `style.css`:
- Primary colors: `--primary-blue: #0066CC`, `--primary-green: #00A878`
- Gradients throughout use `linear-gradient(135deg, var(--primary-blue), var(--primary-green))`
- Responsive breakpoints: `1024px` (tablet) and `768px` (mobile)

### JavaScript Modules (`js/main.js`)
The script initializes four independent modules on `DOMContentLoaded`:
- `initMobileMenu()` — hamburger menu toggle for `≤768px`
- `initHeroSlider()` — auto-advancing carousel on `index.html`, 5-second interval, pauses on hover
- `initScrollEffects()` — Intersection Observer for `.animate-in` class on cards; smooth scroll for anchor links; header shadow on scroll
- `initContactForm()` — form validation and simulated submission (no backend; uses `setTimeout`)

### Shared Components via Copy-Paste
Each HTML page contains a **full copy** of the header and footer HTML — there is no templating system. When updating the navigation, company info in the footer, or copyright text, **all five HTML files must be updated**.

### Navigation Active State
Each page hardcodes `class="active"` on its own nav link in the HTML (e.g., `about.html` has `<a href="about.html" class="active">`). `setActiveNav()` in `main.js` also sets this dynamically based on `window.location.pathname`, but the HTML attribute serves as the initial state.

## Key Conventions

- **Language**: All user-facing content and comments are in Simplified Chinese (zh-CN).
- **Images**: The `images/` folder has no actual images yet. All sections use emoji as visual placeholders. When adding real images, update both HTML `src` attributes and replace the emoji placeholder elements.
- **Contact form**: The form in `contact.html` does not submit to any backend. The `initContactForm()` handler intercepts submission and shows a success message after 1.5 seconds via `setTimeout`. A real backend integration would need to be added here.
- **No linter/formatter configured**: There is no ESLint, Prettier, or CSS linter. Maintain consistency with the existing code style manually.

## Pending Items (from 网站检查报告.md)

- Domain binding and DNS configuration are blocked on ICP filing completion
- Real company logo and images need to replace emoji placeholders
- Map integration (Baidu/Gaode) not yet added to `contact.html`
- `sitemap.xml` and `robots.txt` not yet created
- ICP license number must be added to the footer once approved
