# Northbridge Digital — Responsive Multi-Page Business Website

An original, responsive multi-page business website built with **HTML5**, **CSS3**, and **vanilla JavaScript** — zero build tools or frameworks required. Ready to open in VS Code, push to GitHub, and deploy directly to GitHub Pages, Netlify, or Vercel.

## Pages Included

| Page | File | Key Highlights |
| --- | --- | --- |
| **Home** | `index.html` | Editorial hero, metrics strip, client strip, service overview, 4-step process, selected outcomes, interactive testimonial carousel, CTA band |
| **About** | `about.html` | Mission narrative, core principles, leadership team cards, company milestone timeline |
| **Services** | `services.html` | Filterable service catalog (`All`, `Engineering`, `Design`, `Strategy`, `Growth`), Fixed vs. Monthly pricing toggle, interactive **Project Scope Estimator** that pre-fills the contact form |
| **FAQ** | `faq.html` | Live keyword search, category pills, accessible accordion with smooth transitions, Expand All / Collapse All controls |
| **Contact** | `contact.html` | Accessible validated contact form (URL query pre-fill, live character counter, inline error feedback, receipt confirmation), local inquiry history (`localStorage`), one-click email copy, interactive multi-office switcher |

## Shared Features

- **Responsive Navigation**: Sticky glass header with active-link state and an accessible mobile slide-over drawer (backdrop click & `Escape` key close).
- **Light & Dark Theme Toggle**: Persisted in `localStorage` with automatic `prefers-color-scheme` detection.
- **Progressive Scroll Polish**: Subtle `IntersectionObserver` scroll reveals (respects `prefers-reduced-motion`) and a back-to-top button.
- **Newsletter Signup**: Footer signup with validation and toast feedback.
- **Local Bespoke Imagery**: All editorial photos live inside `assets/images/` so the site works cleanly offline as well as online.

## Folder Structure

```text
multi page business website/
├── index.html
├── about.html
├── services.html
├── faq.html
├── contact.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── favicon.svg
│   └── images/
│       ├── hero-studio.jpg
│       ├── about-team.jpg
│       ├── services-craft.jpg
│       └── contact-lounge.jpg
└── README.md
```

## Running Locally

- **Option 1 (VS Code Live Server)**: Open the folder in VS Code, right-click `index.html`, and select **Open with Live Server**.
- **Option 2 (Python)**: Run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.
- **Option 3 (Direct)**: Double-click `index.html` to open directly in any modern browser.

## Deploying Live

### GitHub Pages
1. Initialize Git and push this folder to a public GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial Northbridge Digital multi-page website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. On GitHub, open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.

### Netlify / Vercel
- Drag and drop the project folder onto Netlify Drop, or connect the GitHub repository in Netlify/Vercel with no build command and `.` as the publish/output directory.

## Connecting the Contact Form to Real Email Delivery

Currently, `contact.html` performs full client-side validation and simulates async submission by saving inquiries in `localStorage` so reviewers can test the flow safely offline.

To deliver emails in production with **Formspree** or **Web3Forms**:
1. Create a free endpoint URL (e.g., `https://formspree.io/f/yourFormId`).
2. Inside `js/main.js` (in `initContact`), replace the `setTimeout(...)` demo block with a `fetch('https://formspree.io/f/yourFormId', { method: 'POST', headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' }, body: JSON.stringify(payload) })` call.
3. Update `hello@northbridge.studio` and phone/address values across the HTML files and `js/main.js` with your real business details.

## License

Built as an original portfolio and internship project implementation.

