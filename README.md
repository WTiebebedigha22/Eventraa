# Eventra Marketing Website

A responsive product and download website for **Eventra**, the event discovery, booking, and planning mobile application.

This site introduces the product, explains its main user journeys, showcases selected application screens, and directs visitors to the Android release.

## Sections

- Product introduction and Android download call to action
- Feature overview
- Getting-started journey
- In-app screen gallery
- Audience and use-case overview
- Download section and project links

## Stack

- Semantic HTML
- CSS with responsive layouts and motion preferences
- Vanilla JavaScript for navigation and page interactions
- Local visual assets in `assets/`

## Run locally

No build step is required. Clone the repository and open `index.html` in a browser, or serve the directory with a local static server:

```bash
git clone https://github.com/WTiebebedigha22/Eventraa.git
cd Eventraa
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Updating the app download

The Android download CTA currently points to the Eventra release asset in the main application repository. Update the URL when a new release is published and verify that the asset is publicly accessible.

The website should not advertise app-store availability until the corresponding store listing is live.

## Content accuracy

Keep feature descriptions aligned with functionality that is actually available in the mobile app. Use genuine screenshots and approved product copy. Do not publish fabricated testimonials, ratings, adoption figures, or contact details.

## Accessibility and performance

- Preserve semantic headings and descriptive image alternative text.
- Keep navigation keyboard accessible.
- Respect `prefers-reduced-motion`.
- Compress large screenshots before publishing.
- Keep external links marked with safe target attributes.

## Related project

- [Eventra mobile application](https://github.com/WTiebebedigha22/Eventra)
