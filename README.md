# React 19 RC and Next.js 15 RC practice demo

A small practice app from mid-2024, created to try the then-release-candidate versions of React 19 and Next.js 15. It shows a parent component whose counter updates every second, and a child component that does not receive that state, as a way to observe re-render behaviour. The React Compiler flag is enabled in `next.config.mjs`.

This is a learning snapshot, not a maintained production app. The dependencies are still pinned to those RC releases.

## Stack

- Next.js 15.0.0-rc (Pages Router)
- React 19 RC
- JavaScript
- Experimental React Compiler (`experimental.reactCompiler`)

## Getting started

```bash
git clone https://github.com/Kawan-idres/React--19-Rc-Next-js-15-RC.git
cd React--19-Rc-Next-js-15-RC
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

```bash
npm run build
npm start
```

## Project structure

- `src/components/Parent.jsx` — increments a counter once a second
- `src/components/child.jsx` — child UI that does not take the counter as a prop
- `src/pages/index.js` — renders the parent component
