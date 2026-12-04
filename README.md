# Beyond the Dimension

An interactive, responsive video editor portfolio for Avnish Sharma, built with React, TypeScript, Vite, Three.js, React Three Fiber, Drei, Framer Motion, and Lucide.

## Run locally

```bash
npm install
npm run dev
```

Vite prints the local preview URL (usually `http://localhost:5173`). Create a production build with `npm run build`; preview it with `npm run preview`.

## Personalize before publishing

- Update the email, WhatsApp, Instagram, and LinkedIn values in `src/data/config.ts`.
- Replace the six concept entries, artwork, descriptions, techniques, and software in `src/data/projects.ts`. Entries are explicitly labeled as personal studies or concept work; replace those labels with accurate project context.
- Add a playable video URL to a project's optional `video` field in `src/data/projects.ts`. The project dialog will then offer a video player.
- Replace the abstract portrait in `src/App.tsx` with a profile image if desired.
- Connect the contact form to a form endpoint if you prefer direct submissions; it currently prepares an email through the visitor's mail app.

## Deploy with GitHub Pages

The workflow in `.github/workflows/pages.yml` builds the site and deploys it to GitHub Pages whenever `main` is updated. In the repository settings, open **Pages** and set the build source to **GitHub Actions**. The Vite configuration automatically uses the repository path for project Pages sites and the root path for `*.github.io` sites.

The 3D ocean scene is procedurally generated and lazy-loaded. It uses no external model or texture files. The atmospheric artwork and portrait are intentional replaceable placeholders.

