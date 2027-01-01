# AGENTS.md

Recettes is a personal recipe collection: Markdown files rendered by a small static React 19 + TypeScript + Vite PWA. There is no backend. It is deployed to GitHub Pages under `/recettes/`.

## Commands

```bash
npm ci           # install (npm only; keep package-lock.json in sync)
npm run dev      # dev server at http://localhost:5173/recettes/
npm run lint     # ESLint
npm run build    # type-check (tsc -b), then build to dist/
npm run preview  # serve the production build
```

There is no test suite. Run `npm run lint` and `npm run build` before every commit. CI runs both only on pushes to `main`, as part of the deploy, so nothing checks a branch or pull request for you.

## How it works

- `src/recipes/*.md`: one file per recipe. The filename without `.md` is the recipe's id and its URL (`/#/<slug>`).
- `plugins/recipes-index-plugin.ts`: Vite plugin that reads those files and exposes `virtual:recipes-index`, sorted by title. Never maintain a recipe list by hand.
- `src/vite-env.d.ts`: types for that virtual module. Keep them in step with the plugin's `RecipeIndex` and the `Recipe` interface in `src/RecipeList.tsx`.
- `src/App.tsx`: routes. `src/RecipeList.tsx` is the home page; `src/Recipe.tsx` imports one Markdown file on demand and renders it with `react-markdown`.
- `src/index.css`: all custom styles, on top of `github-markdown-css`.

## Adding a recipe

Add one file to `src/recipes/`; no code change is needed.

- Write the recipe in English, but keep the title in its original language, with its accents.
- Name the file with the slugified title: lowercase ASCII, hyphens for spaces, no accents (`Poğaça` becomes `pogaca.md`).
- Translate faithfully. Do not invent missing quantities, times or servings; leave the line out instead.
- Remove navigation, ads and anything else that is not the recipe.

```markdown
# Quiche provençale

**Prep:** 30 min / **Cook:** 45 min / **Total:** 1h15

**Serves:** 6

## Ingredients

- 3 eggs

## Directions

1. Unroll the puff pastry.
```

The time and servings lines are optional. The plugin only extracts times when `**Prep:**` is followed directly by `**Cook:**`; the list page does not show them today.

## Gotchas

- Restart `npm run dev` after adding, renaming or deleting a recipe. The index refreshes only when an existing file is edited.
- Keep `HashRouter`. GitHub Pages returns a 404 when a `BrowserRouter` URL is reloaded.
- The `/recettes/` base path is set in `vite.config.ts` and repeated in the PWA manifest there (`start_url` and icons). Change them together.
- The PWA service worker can serve an old build. If a change does not show up in `preview` or production, clear the site data.
- `react-markdown` has no plugins configured, so GitHub extras such as tables and task lists do not render.

## Commits

- Use Conventional Commits: `<type>: <description>`, with type `feat`, `fix`, `docs`, `refactor`, `style`, `test` or `chore`. A new recipe is a `feat`.
- Make one logical change per commit. Add a body only for substantial changes, as 2 to 4 bullets.
- Pushing to `main` publishes the site immediately.
