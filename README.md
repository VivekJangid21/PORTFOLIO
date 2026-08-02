# Vivek Jangid — Portfolio

A modern, animated personal portfolio built with React, Vite, Tailwind CSS, and Framer Motion.

## Run it

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

Build for production:

```bash
npm run build
```

The output goes to `dist/`, ready to deploy on Vercel, Netlify, or any static host.

## Where to edit things

- **Personal info, projects, skills** — all in `src/data/portfolioData.js`. Update name, email, GitHub URL, project descriptions/links, and skill lists there; every component reads from this one file.
- **Resume** — drop your PDF at `public/resume.pdf`. The Resume button in the navbar already points to `/resume.pdf`.
- **Colors / theme** — CSS variables live in `src/index.css` under `@theme` (dark) and `:root.light` (light mode override). Change `--color-primary`, `--color-accent`, etc. to restyle the whole site.
- **Fonts** — also in `src/index.css`, loaded via Google Fonts (Space Grotesk for display, Inter for body, JetBrains Mono for code-style accents).
- **Adding a new project** — add an object to the `projects` array in `portfolioData.js` (title, description, technologies, features, github, live). `Projects.jsx` renders them automatically.
- **Sections** — each section is its own component in `src/components/` (`Hero.jsx`, `About.jsx`, `Projects.jsx`, `Skills.jsx`, `Contact.jsx`, `Navbar.jsx`, `Footer.jsx`). `App.jsx` composes them in order.

## Notes

- Dark mode is the default; the toggle persists your choice in `localStorage`.
- The contact form has no backend — on submit it opens the visitor's email client via a `mailto:` link pre-filled with their message.
- Animations respect `prefers-reduced-motion`.
- Placeholder links (`#`) are used for GitHub/live demo URLs that aren't set yet — replace them in `portfolioData.js` when ready.
