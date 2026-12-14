# NexaFlow Landing Page

A responsive static landing page for **NexaFlow**, a fictional SaaS productivity brand. This project was created for the Oasis Infobyte Web Development Internship.

## Internship Task

- **Program:** Oasis Infobyte Web Development Internship
- **Level:** Level 1
- **Task:** Task 1 — Landing Page

## Technologies

- HTML5 for the semantic page structure
- CSS3 for layout, styling, responsive behavior, and interactions
- Google Fonts for DM Sans and Manrope typography, with system font fallbacks

No JavaScript, backend services, or external UI frameworks are used.

## Features

- Sticky navigation with links to the page’s main sections
- Hero content with a headline, supporting copy, and two calls to action
- Product dashboard preview and trust-logo row
- Three feature cards, a three-step workflow section, and customer testimonials
- Closing call to action and footer with contact and social links
- Keyboard skip link, visible focus styles, semantic landmarks, and reduced-motion support
- Hover transitions and CSS-built dashboard and workflow illustrations

The calls to action navigate to page sections or open email links. The page does not implement sign-in, forms, or other backend functionality.

## Responsive Design

CSS Grid and Flexbox adapt the layout across desktop, tablet, and mobile viewports. Media queries at 1050px, 760px, 520px, and 360px adjust the page columns, card layout, spacing, and navigation. The narrowest navigation layout keeps three section links visible.

## Project Structure

```text
WebDev-L1-LandingPage/
├── index.html
├── style.css
├── README.md
└── assets/
```

The `assets/` folder is available for project images. No image files are currently required by the page.

## Run Locally

1. Open the `WebDev-L1-LandingPage` folder in Visual Studio Code.
2. Install the **Live Server** extension if it is not already installed.
3. Open `index.html`, then select **Go Live** in the VS Code status bar, or right-click the file and choose **Open with Live Server**.
4. The landing page opens in your browser. No build or dependency-install step is required.

## Testing and Verification

The page was manually checked in a browser at viewport widths of 320px, 360px, 390px, 768px, 1024px, and 1440px.

- No horizontal overflow was detected at the tested widths.
- The navigation remained sticky while scrolling, and its visible section links were checked at narrow widths.
- All 19 in-page fragment links resolved to existing elements; no duplicate IDs were found.
- The linked stylesheet loaded, every HTML class had a matching CSS selector, and the HTML tag structure was checked.
- No browser console errors, page errors, or failed requests were detected during the local-page check.

These are manual and browser-based checks; no automated test suite is configured.

## Screenshot

> **Screenshot placeholder:** Add a captured page preview at `assets/nexaflow-landing-page.png`, then replace this note with:
> `![NexaFlow landing page](./assets/nexaflow-landing-page.png)`

## GitHub Repository

- **Repository URL:** Not provided yet. Add the GitHub repository URL here when it is available.

## Demo Links

The contact address uses the reserved `.example` domain, and the social links currently point to generic platform homepages. Replace these demo placeholders with real NexaFlow contact and profile URLs before publishing.

## Author

**Kovvada Haritha**
