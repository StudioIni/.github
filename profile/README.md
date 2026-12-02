# StudioIni — Template Catalog

Reusable, production-ready fullstack application templates by **StudioIni**.
Every template ships with **1-command Docker startup**, centralized client branding (`src/config/brand.ts`), and local self-hosted databases.

---

## Available Templates

| Template | Variants | Stack | Highlights | Repo |
| --- | --- | --- | --- | --- |
| **StudioIni POS** | Multi-booth F&B POS | React, Vite, Tailwind CSS, Express, MySQL (Drizzle), Docker | Cashier POS, customer display, photo attendance, shift closing, finance & payroll, 30-day demo seeder | [`StudioIni/studioini-pos`](https://github.com/StudioIni/studioini-pos) *(Private)* |
| **StudioIni Marketplace** | `outdoor-marketplace` *(more variants coming)* | React, TanStack Start, Tailwind CSS, Express, MySQL 8, Docker | Rental & sales catalog, no-login checkout, automatic receipt tracking, scheduled promos, Admin CRUD & CSV reports | [`StudioIni/studioini-marketplace`](https://github.com/StudioIni/studioini-marketplace) *(Private)* |

---

## Spin Up a New Client Project

```bash
# Create a private client repository directly from any StudioIni template
gh repo create <client-repo-name> --template StudioIni/<template-name> --private --clone
cd <client-repo-name>
```

Then follow the **New Client Setup Checklist** in that template's `README.md` to configure branding, logo, colors, and `.env` credentials.

---

## Adding New Templates or Variants

- **New product category** (e.g. Booking, Invitation, Inventory) → Create a new private **Template Repository** in `StudioIni`, tag with `studioini` + `template`, and add a row to the table above.
- **New marketplace niche** (e.g. Fashion, Camera Rental, Electronics) → Add a new variant folder inside [`StudioIni/studioini-marketplace`](https://github.com/StudioIni/studioini-marketplace) under `variants/<variant-name>/`.
