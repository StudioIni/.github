# StudioIni — Template Catalog & Client Kits

Reusable, production-ready fullstack application templates and client documentation playbooks by **StudioIni**.
Every application template ships with **1-command Docker startup**, centralized client branding (`src/config/brand.ts`), and local self-hosted databases.

---

## Available App Templates

| Template | Variants | Stack | Highlights | Repo |
| --- | --- | --- | --- | --- |
| **StudioIni POS** | Multi-booth F&B POS | React, Vite, Tailwind CSS, Express, MySQL (Drizzle), Docker | Cashier POS, customer display, photo attendance, shift closing, finance & payroll, 30-day demo seeder | [`StudioIni/studioini-pos`](https://github.com/StudioIni/studioini-pos) *(Private)* |
| **StudioIni Marketplace** | `outdoor-marketplace` *(more variants coming)* | React, TanStack Start, Tailwind CSS, Express, MySQL 8, Docker | Rental & sales catalog, no-login checkout, automatic receipt tracking, scheduled promos, Admin CRUD & CSV reports | [`StudioIni/studioini-marketplace`](https://github.com/StudioIni/studioini-marketplace) *(Private)* |

---

## Client Kits & AI Playbooks

| Kit | Includes | Usage | Repo |
| --- | --- | --- | --- |
| **Client README Template** | [`templates/CLIENT_README_TEMPLATE.md`](https://github.com/StudioIni/.github/blob/main/templates/CLIENT_README_TEMPLATE.md) | Standard README format for every client repo: centered client logo & badges, proposal-aligned **Status** tables with `geps.dev/progress` bars, `docs/` PDF links, dual **RBAC Mermaid flowcharts**, Docker/Dev guide, and production security checklist | [`StudioIni/.github`](https://github.com/StudioIni/.github/blob/main/templates/CLIENT_README_TEMPLATE.md) *(Public)* |
| **Showcase & Tutorial PDF Kit** | `SHOWCASE-GUIDE.md`, official StudioIni logos (`studioini-light.png`, `studioini-dark.png`), Playwright capture & PDF generator templates | Generate **Mode A** (Panduan Lengkap + Callout Tombol `1/2/3`, scroll & modal continuations) or **Mode B** (Visual Showcase Ringkas — Desktop Landscape 1-Up & Mobile Landscape 2-Up) | [`StudioIni/studioini-showcase-kit`](https://github.com/StudioIni/studioini-showcase-kit) *(Private)* |
| **Client Proposal Generator** | `PROPOSAL-GUIDE.md`, official `proposal/TEMPLATE_PROPOSAL.docx` | Paste any new client's requirements and let AI generate a fully styled **StudioIni Proposal Penawaran** (`.docx` & `.pdf`) preserving all headers, footers, branding, and 10 structured tables | [`StudioIni/studioini-showcase-kit`](https://github.com/StudioIni/studioini-showcase-kit) *(Private)* |
| **2D Animation Video Kit** | `STUDIO_INI_CONTEXT.md`, official transparent `studio_ini_logo.png`, rigged 2D mascot (12 expressions + real-time lip-sync), 14 procedural SFX, animated UI engine, auto thumbnail & caption generator | Give an AI agent a script + voiceover MP3 to generate a ready-to-post `720x1280` 2D explainer video (`.mp4`), matching StudioIni cover thumbnail (`_thumbnail.png`), and social caption (`_caption.txt`) | [`StudioIni/studioini-animation-kit`](https://github.com/StudioIni/studioini-animation-kit) *(Private)* |

---

## Spin Up a New Client Project

```bash
# 1. Create a private client repository directly from any StudioIni template
gh repo create <client-repo-name> --template StudioIni/<template-name> --private --clone
cd <client-repo-name>

# 2. Apply the standard StudioIni client README template
curl -fsSL https://raw.githubusercontent.com/StudioIni/.github/main/templates/CLIENT_README_TEMPLATE.md -o README.md
```

Then:
1. Follow the **New Client Setup Checklist** in the app template to configure branding, logo (`public/logo.png`), colors, and `.env` credentials.
2. Replace all `{{PLACEHOLDERS}}` in `README.md` to match the client's proposal deliverables and RBAC roles.
3. Keep all client PDFs (`Proposal`, `Showcase`, `Tutorial-Panduan`) neatly inside the `docs/` folder (never in the repository root).

---

## Adding New Templates or Variants

- **New product category** (e.g. Booking, Invitation, Inventory) → Create a new private **Template Repository** in `StudioIni`, tag with `studioini` + `template`, and add a row to the table above.
- **New marketplace niche** (e.g. Fashion, Camera Rental, Electronics) → Add a new variant folder inside [`StudioIni/studioini-marketplace`](https://github.com/StudioIni/studioini-marketplace) under `variants/<variant-name>/`.
