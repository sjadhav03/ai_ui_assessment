# AI UI Assessment (Frontend-Only Prototype)

**Tech Stack:** Next.js (pages router) + TypeScript (`strict`), Tailwind CSS, Storybook  
**Deployment Targets:** Vercel / Netlify / GitHub Pages (via `next export` if desired)

## 1) Research

**Reviewed UIs (3–5):**
- **OpenAI Playground** – Clear model/parameter controls with a large prompt area; excellent for quick iteration.
- **Anthropic Claude UI** – Conversational-first layout with gentle typography, shows inline citations.
- **Hugging Face Spaces** – Heterogeneous UIs but common pattern: sidebar controls + main inference area.
- **Microsoft Copilot Lab** – Prompt templates and task-focused presets exposed as cards.

**Chosen Features (6–8) to combine:**
1. Model selector (dropdown) with provider labels.
2. Prompt editor with **template picker** (save/load from mock API).
3. Parameters panel with sliders for **temperature, topP, maxTokens**.
4. Chat/output area showing **user → assistant** pairs.
5. Actions on responses: **Copy** + **Download JSON**.
6. **Theme toggle** (light/dark) persisted to `localStorage`.
7. **Responsive** layout across breakpoints.
8. Data layer pulls from **mock API** (`/api/models`, `/api/templates`, `/api/respond`).

## 2) Design

**Mockup (Figma/XD):** A simple 3-column layout
- **Left Sidebar:** Model selector + Parameters + Theme toggle.
- **Main:** Chat history (top) + Prompt editor (bottom).
- **Right Sidebar (md+):** About/Help, optional.

**Tailwind Token Mapping:**
- **Spacing:** `p-4`, `gap-4`, `rounded-2xl`
- **Colors:** `bg-white/gray-900`, `text-gray-900/100`, `bg-blue-600` for CTAs
- **Typography:** `text-sm`, `text-lg`, `font-semibold`
- **Radius:** `rounded-2xl`
- **Focus:** global `:focus-visible` ring via CSS

> Include design screenshots or link to Figma file here.

## 3) Development

- **State Management:** lightweight React Context (`context/AppContext.tsx`).
- **Mock API:** Next API routes
  - `GET /api/models` – list of models
  - `GET /api/templates` – prompt templates
  - `POST /api/respond` – simulated model response (echo + params)
- **Accessibility:**
  - Keyboard navigable controls, `aria-label`s, focus rings.
  - Modal uses `aria-modal` with backdrop.
- **Responsiveness:** `grid` with `md:` columns, mobile-first.
- **Storybook:** stories for **Button, Slider, Modal, ChatBubble** in `/stories`.
- **Theme:** persisted in `localStorage`, toggles `documentElement.classList('dark')`.

### Running Locally
```bash
pnpm i # or npm i / yarn
pnpm dev # http://localhost:3000
pnpm storybook # Storybook on http://localhost:6006
```

### Deploy
- **Vercel:** Import repo → framework `Next.js` → Deploy.
- **Netlify:** Next adapter auto-detected.

---

### Known Limitations
- The `/api/respond` endpoint **simulates** responses (no real LLM calls).
- Templates are read-only; saving user templates would be a small extension.

### Folder Structure
```
ai-ui-assessment/
├─ pages/
│  ├─ index.tsx
│  └─ api/
│     ├─ models.ts
│     ├─ templates.ts
│     └─ respond.ts
├─ components/ (Button, Modal, Slider, ChatBubble, etc.)
├─ context/ (AppProvider)
├─ stories/ (Storybook stories)
├─ styles/globals.css
├─ .storybook/
├─ tailwind.config.js
├─ tsconfig.json
└─ README.md
```
