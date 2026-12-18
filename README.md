# Cloud Automate Website

A marketing website for Cloud Automate, designed with a modern security and automation brand look inspired by the reference design.

## Open locally

From this folder, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Highlights

- Hero section with the key message: "Experience It: Pay Only for Results"
- About, services, process, portfolio, testimonials, team, FAQ, and contact sections
- Multi-language support: English, Italiano, and Español (language picker in the header, saved in `localStorage`)
- Dark / light ("day") mode toggle in the header, dark mode by default (saved in `localStorage`)
- Responsive layout for desktop and mobile
- Contact form, private admin section, message logging, and saved history
- Password-protected team management with photo upload and local browser storage

## Languages and theme

- UI translations live in `translations.js` (`window.CLOUD_I18N` with `en`, `it`, and `es` dictionaries).
- Elements are translated through `data-i18n`, `data-i18n-html`, `data-i18n-placeholder`, `data-i18n-aria`, `data-i18n-title`, `data-i18n-alt`, and `data-i18n-content` attributes.
- Theme colors are CSS variables in `styles.css`; the light theme overrides them under `[data-theme="light"]`.
- If no language has been chosen yet, the site uses the browser language when it is English, Italian, or Spanish; otherwise it falls back to English.
