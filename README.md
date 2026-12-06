<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Overview"/>

<a href="https://github.com/chilkotikartik/fullstack"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=Overview%20%E2%80%94%20React%20%C2%B7%20TypeScript%20%C2%B7%20Tailwind%20CSS%3BFusion%20Starter%20pairs%20a%20React%20%2B%20Radix%20UI%20%2B%20Tailwind%20CSS%20single-page%20client%20%28client/%29%20with%20an%20...%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="Overview animated summary"/></a>

<img src="https://img.shields.io/badge/React-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="React"/> <img src="https://img.shields.io/badge/TypeScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="TypeScript"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Tailwind CSS"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Overview

**Fusion Starter** pairs a React + Radix UI + Tailwind CSS single-page client (`client/`) with an Express API server (`server/`), shared end-to-end TypeScript contracts (`shared/api.ts`), Vitest test runner, and serverless Netlify Functions deployment (`netlify/`).

## Key Highlights

- **Shared Type Contracts (`shared/api.ts`):** End-to-end typed request/response schemas validated with `zod`.
- **Unified Dev Server (`vite.config.ts` & `vite.config.server.ts`):** Separate client SPA and Node server builds.
- **Serverless Ready (`netlify/functions`, `netlify.toml`):** Deploy directly to Netlify or containerize via `.dockerignore`.
- **Tested & Typed:** Built-in `vitest --run` and `tsc` typechecking scripts.

## Getting Started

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

## Project Structure

```text
.
├── client/         # React SPA (components, hooks, lib, pages, App.tsx)
├── server/         # Express server, routes, and Node build entry
├── shared/         # Shared TypeScript API types (api.ts)
├── netlify/        # Netlify serverless functions
└── vite.config.ts  # Vite client & server configurations
```

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=OVERVIEW%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
