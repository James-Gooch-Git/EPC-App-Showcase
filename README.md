# EPC Improvement Recommendation Tool

A full-stack web application that helps UK property assessors generate professional Energy Performance Certificate (EPC) improvement reports for domestic properties.

Assessors upload RdSAP XML exports from tools like Elmhurst Energy; the platform parses the property data, calculates the most cost-effective pathway to a target EPC band, and produces a formatted DOCX report ready to send to landlords and clients.

---

## Features

- **RdSAP XML parsing** — ingests exports from Elmhurst and other accredited assessment tools
- **Cost engine** — estimates per-measure improvement costs (insulation, heating, glazing, etc.)
- **Pathway optimiser** — finds the cheapest route to a target EPC band (e.g. E to C)
- **Report generation** — produces branded DOCX recommendation reports
- **Role-based dashboard** — separate flows for assessors, landlords, and admins
- **File storage** — document uploads and retrieval via AWS S3
- **Payments** — Stripe integration for report credits

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database | PostgreSQL via Prisma ORM |
| Auth | NextAuth.js |
| Storage | AWS S3 |
| Payments | Stripe |
| Testing | Vitest |
| Deployment | Vercel |

---

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│                 Next.js App                 │
│   ┌──────────────┐   ┌───────────────────┐  │
│   │  Pages / UI  │   │    API Routes     │  │
│   └──────────────┘   └────────┬──────────┘  │
└────────────────────────────────┼────────────┘
                                 │
           ┌─────────────────────┼─────────────────────┐
           │                     │                     │
    ┌──────▼──────┐     ┌────────▼────────┐   ┌───────▼───────┐
    │   Prisma    │     │  RdSAP XML      │   │    Report     │
    │ (PostgreSQL)│     │    Parser       │   │   Generator   │
    └─────────────┘     └────────┬────────┘   └───────────────┘
                                 │
                        ┌────────▼────────┐
                        │  Cost Engine +  │
                        │ Pathway Optimiser│
                        └─────────────────┘
```

---

## Screenshots

*Contact me for a live demo or walkthrough.*

---

## Source Code

This is a portfolio showcase. The full source code is private as this project has commercial potential.

**Interested in the codebase or a walkthrough?** Reach out via [GitHub](https://github.com/James-Gooch-Git) or [email](mailto:gewainwright@gmail.com).
