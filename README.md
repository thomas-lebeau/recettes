# Recettes

A personal collection of recipes, written in Markdown and published as a small installable web app:
https://thomas-lebeau.github.io/recettes/

Built with React, TypeScript and Vite, and deployed to GitHub Pages on every push to `main`.

## Development

```bash
npm ci
npm run dev
```

Then open http://localhost:5173/recettes/.

| Command           | What it does                       |
| ----------------- | ---------------------------------- |
| `npm run dev`     | Start the development server       |
| `npm run lint`    | Run ESLint                         |
| `npm run build`   | Type-check and build to `dist/`    |
| `npm run preview` | Serve the production build locally |

## Adding a recipe

Add a Markdown file to `src/recipes/`. It appears in the list automatically, and its filename becomes its URL.

See [AGENTS.md](AGENTS.md) for the recipe format, the project structure and the commit conventions.
