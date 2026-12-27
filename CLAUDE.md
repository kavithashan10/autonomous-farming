# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Farm Pilot**: an autonomous farming system. There are two separate, self-contained front ends, each a single HTML file with inline CSS and JS, no build step, and no package manager or tests:

- `index.html`: the main product, a responsive website with a live farm dashboard.
- `farm-assistant.html`: an earlier, separate phone-app prototype (phone width only).

Everything is **simulated in the browser**. Nothing connects to real sensors, machines, weather or an AI model.

Other files: `IMAGE-PROMPTS.md` (prompts for generating real photos to use on the site) and `.claude/launch.json` (local server config).

## Running and deploying

- **Local:** `.claude/launch.json` defines a `farm-pilot` server (a tiny Node static server) on http://localhost:5173, started with `preview_start`. Opening the HTML files directly in a browser also works.
- **Smoke test:** in the browser console, loop over `Object.keys(P)` setting `L.tab` and calling `render()`; check for errors and for sideways scroll (`document.documentElement.scrollWidth > innerWidth`). For the phone app, loop over `S.tab` values `today|fields|map|fleet|chat`.
- **Production:** deployed to Vercel as project `farm-pilot-site` at https://farm-pilot-site.vercel.app. Deploy from a clean folder containing only `index.html` (so notes and config are not published), using `npx vercel deploy --prod --yes`. The Vercel CLI is not installed globally; use `npx`. Redeploy after every change to `index.html`.

## Website (`index.html`)

**Page structure:** nav, orange hero band (headline beside an animated SVG farm scene with live field chips and activity feed), `#live` dashboard, `#features`, dark `#how` band, `#control` (Ask first / Autopilot decision card), `#fleet`, closing orange band `#start`, black footer. There is no demo wording, request form or dark mode.

**Design:** follows a Replicate-inspired spec the user supplied. Warm cream canvas (`--canvas`), a single orange accent (`--primary`) used only for the hero band, closing band and nav CTA, a dark `#how` band, fully rounded pill buttons and tabs with 10/16px cards, hairline borders, no shadows on cream. Fonts: Bricolage Grotesque (display, tight line-height and negative letter-spacing), Inter (body), JetBrains Mono (labels and timestamps). Change colours in `:root`; the dashboard script uses legacy aliases (`--blue`, `--green`, `--sun`) that map onto this palette. The user asked for tight spacing, so keep section padding around 64px (44px on phones) and avoid large empty areas. The hero panel sits beside the headline rather than below it.

**Dashboard and simulation:** one global state object `L` (weather, tank, four fields with soil and crop data, machines, log, `auto`, `tab`). A 1.5 s `setInterval` updates moisture, pH, EC, NPK, NDVI, weather, tank level and machine progress, then calls `render()`, which redraws the active tab panel (`P` maps tab names to `pOverview`, `pSoil`, `pCrops`, `pWeather`, `pWater`, `pMach`) and the hero chips and feed. Buttons call `irrig()` and `mc()` (machine commands), which mutate `L`. `alerts()` derives warnings from `L`. **Autopilot** (`L.auto`) starts irrigation on fields that fall 15 points below target; it is shared between the dashboard toggle and the `#control` section through `setMode()`, which also sets `L.auto` and calls `render()`.

## Phone app (`farm-assistant.html`)

Global state `S` (fields, machines, decisions, log, chat, weather, trend and cell grids, plus `tab`, `mode`, `selField`, `layer`). Each of the five tabs (Today, Fields, Map, Fleet, Assistant) is a function returning an HTML string; `render()` rebuilds `#view` from `S`, and inline `onclick` handlers mutate `S`. A 2 s tick is the simulation. `resolve(id, yes)` handles decisions by `decision.act` (`skipNorth`, `irrigOrch`). The assistant's `reply()` is regex keyword matching, not an LLM. `render()` skips the Assistant tab while its input is focused. It is a local rebuild of a prototype made in a claude.ai chat, so it may differ from the original.

## Planned direction

Real sensor, machine and weather data (this would need a backend); replacing `reply()` with Claude via the API; real field boundaries from GPS or drone imagery; real photos from `IMAGE-PROMPTS.md`; possibly an Android app (Expo/React Native).
