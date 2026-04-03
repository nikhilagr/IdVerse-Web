# Claude Instructions for IdVerse-Web

## About the Developer
Nikhil is a Java backend engineer learning frontend. Explain frontend concepts using Java analogies specifically — e.g., components = Java classes with a `render()` method, `package.json` = `pom.xml`, `npm` = Maven, hooks = lifecycle methods, props = constructor arguments, state = instance fields, `useEffect` = `@PostConstruct`. Avoid assuming any frontend knowledge.

## Learning Log — `learn.md`
This project has a `learn.md` file that serves as Nikhil's personal frontend learning reference.

**When to update `learn.md`:**
- Any time a new frontend concept is introduced (a new hook, pattern, library feature, etc.)
- When adding a new tool or dependency to the project
- When a concept comes up that has a good blog post or official doc worth reading

**How to update `learn.md`:**
- Add the concept under the relevant existing section, or create a new section if it doesn't fit
- Always use Java analogies — Spring Boot, Maven, JVM, interfaces, annotations, etc.
- Always include a short code example
- Include at least one "Read more" link (prefer official docs, then well-known blogs like Kent C. Dodds, Josh Comeau, or the React/Vite/Tailwind official blogs)
- Keep entries concise — this is a reference, not a tutorial

## Code Style
- TypeScript everywhere — no plain `.js` files in `src/`
- Prettier config is in `.prettierrc` — run `npm run format` before committing
- Single quotes, no semicolons, 2-space indent, trailing commas

## Project Stack
- Vite + React 19 + TypeScript
- Tailwind CSS v4 (via `@tailwindcss/vite` — no `tailwind.config.js` needed)
- React Router v7
- ESLint + Prettier
