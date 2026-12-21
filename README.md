# Hrishikesh More | Software Engineer
A responsive, original personal portfolio showcasing selected professional experience, education, technical skills, and three featured projects in this order:

1. AI-Powered Finance App
2. Meet Platform
3. Valorant Stats

## Stack
HTML, CSS, vanilla JavaScript, Vite. No database or server-side API is needed.

## Run locally
Use Node.js 22.12+ (Node.js 24 LTS recommended) and npm.

```sh
npm ci
npm run dev
```

Open the localhost URL shown by Vite (typically http://localhost:5173).

## Production build
```sh
npm run build
npm run preview
```

## Edit the portfolio
- `index.html`: content, sections, navigation, contact links.
- `src/app.js`: featured project data, filters, search, theme, project dialogs and contact email draft.
- `src/styles.css`: layout, colors, responsive styles and themes.
- `public/assets/`: photo and downloadable résumé.

The project thumbnails are illustrative previews, not actual screenshots. The contact form opens a prefilled email draft; it does not transmit messages itself. Review personal contact information in the résumé before publishing.

## Deploy on Vercel
Create an empty repository named `hrishikesh-portfolio` under your GitHub account, push this folder, and import the GitHub repository at https://vercel.com/new. Use Vite as the framework preset, the root directory as `./`, and `npm run build` as the build command with `dist` as the output directory. These settings are also included in `vercel.json`. No environment variables are required.
