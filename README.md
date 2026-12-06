<div align="center">

# ⚙️ Fusion Starter — Full-Stack TypeScript Monorepo (`fullstack`)

**Production-ready React + Vite + Tailwind + Express + Zod + Netlify Functions full-stack starter.**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vitest](https://img.shields.io/badge/Tested_with-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Fusion Starter** pairs a React + Radix UI + Tailwind CSS single-page client (`client/`) with an Express API server (`server/`), shared end-to-end TypeScript contracts (`shared/api.ts`), Vitest test runner, and serverless Netlify Functions deployment (`netlify/`).

## ✨ Key Highlights

- **Shared Type Contracts (`shared/api.ts`):** End-to-end typed request/response schemas validated with `zod`.
- **Unified Dev Server (`vite.config.ts` & `vite.config.server.ts`):** Separate client SPA and Node server builds.
- **Serverless Ready (`netlify/functions`, `netlify.toml`):** Deploy directly to Netlify or containerize via `.dockerignore`.
- **Tested & Typed:** Built-in `vitest --run` and `tsc` typechecking scripts.

## 🚀 Getting Started

```bash
npm install
npm run dev         # Start Vite dev server
```

### Scripts

| Command | Action |
|---|---|
| `npm run dev` | Run local development server |
| `npm run build` | Build both client SPA (`dist/spa`) and server (`dist/server`) |
| `npm start` | Run compiled production server (`node dist/server/node-build.mjs`) |
| `npm test` | Run Vitest test suite (`vitest --run`) |
| `npm run typecheck` | Run TypeScript typechecking (`tsc`) |

## 📂 Project Structure

```text
.
├── client/         # React SPA (components, hooks, lib, pages, App.tsx)
├── server/         # Express server, routes, and Node build entry
├── shared/         # Shared TypeScript API types (api.ts)
├── netlify/        # Netlify serverless functions
└── vite.config.ts  # Vite client & server configurations
```
