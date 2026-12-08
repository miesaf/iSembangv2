# Status

- Moved from Vue CLI 4.4 + Vue 2.6 + Firebase 7 to **Vite 8 + Vue 3.5 + Firebase 13 (modular API)** on 2026-11-27
  (PR #9), which cleared 171 alerts. Router 4 (`createWebHistory`), Vuex 4.
- `src/main.js` is not in git: every clone must recreate it from `main.js.example` with the Firebase config pasted in
  (an old Firebase v7 `main.js` won't build).
- History-mode routes need an `index.html` fallback on the web server.
- Real sign-in and chat were not tested (they need the real Firebase project).
- 0 open alerts on 2026-11-28. Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
