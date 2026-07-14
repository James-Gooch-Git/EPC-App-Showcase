# Recommendation Hunter

Recommendation Hunter is a full-stack energy-assessment platform for turning UK domestic property evidence into structured, costed EPC improvement pathways and professional recommendation reports.

[Open the public beta](https://recommendation-hunter.vercel.app/) · [View the developer's GitHub profile](https://github.com/James-Gooch-Git)

> **Beta software:** the hosted application is available for demonstration, but it remains under active development. Outputs must be reviewed by a qualified professional and should not be treated as a substitute for an accredited energy assessment or professional advice.

## Portfolio context

I am the product's 50/50 co-founder and sole software developer. I designed and implemented the application architecture, data model, ingestion pipeline, improvement engine, report generation, assessor workflow, testing strategy and deployment workflow.

This repository is a documentation-only portfolio showcase. The commercial source code, credentials, assessment documents and operational data remain private.

## The problem

Producing an improvement plan from an EPC assessment involves more than listing generic recommendations. An assessor may need to reconcile structured RdSAP data with worksheet evidence, identify inconsistencies, select compatible measures, estimate costs, understand interactions between measures and explain a realistic route towards a target EPC band.

Recommendation Hunter is designed to make that process more consistent and auditable:

1. Create or purchase a recommendation slot.
2. Lock the slot to a property address.
3. Capture a reference EPC snapshot where available.
4. Upload an RdSAP XML export or supported worksheet evidence.
5. Cross-check the evidence against the property and previous uploads.
6. Parse the assessment into a structured property model.
7. Calculate and compare improvement pathways.
8. Review proposed measures, costs and assumptions.
9. Generate an editable DOCX report for professional review.

## Current beta capabilities

### Assessment ingestion

- Parses RdSAP XML exports into typed property and assessment data.
- Supports worksheet PDF ingestion, including an optional paired input-summary document.
- Records upload attempts and acceptance outcomes for traceability.
- Cross-checks evidence against the selected property and a slot-level fingerprint.
- Uses accept, warn, block and administrative-review outcomes rather than silently trusting every upload.

### Recommendation engine

- Represents fabric, glazing, heating, hot-water and renewable-energy measures.
- Estimates measure costs using configurable assumptions.
- Compares combinations of improvements against a target EPC band.
- Accounts for measure compatibility, ordering and interactions where modelled.
- Produces a structured pathway for assessor review rather than presenting an opaque answer.

### Reporting

- Generates editable Microsoft Word (`.docx`) recommendation reports.
- Combines property evidence, selected measures, costs and explanatory content.
- Stores generated reports against the relevant assessment workflow.
- Keeps the final professional decision with the assessor.

### Assessor and administration workflows

- Account authentication and role-aware dashboards.
- Recommendation-slot lifecycle and property ownership checks.
- Payment checkout and webhook-driven slot creation.
- Address search and EPC certificate lookup integrations.
- Administrative handling for divergent or exceptional submissions.
- Local file-storage fallback for development and S3-compatible storage for deployment.

### Visual property tooling

The private codebase also contains an assessor-facing graphics workspace for reviewing floor-plan, roof and floor information. It includes editable 2D property geometry and a read-only Three.js projection used to visualise heat-loss walls, party-wall exceptions, insulation spans and openings. This area is still evolving and should be treated as beta functionality.

## Architecture

```mermaid
flowchart LR
    A[Assessor] --> UI[Next.js application]
    UI --> AUTH[Authentication and access policy]
    UI --> API[App Router API handlers]
    API --> SLOT[Recommendation-slot workflow]
    API --> INGEST[XML and PDF ingestion]
    INGEST --> TRUST[Property and fingerprint checks]
    TRUST --> ENGINE[Cost and pathway engine]
    ENGINE --> REPORT[DOCX report generator]
    SLOT --> DB[(PostgreSQL via Prisma)]
    TRUST --> DB
    ENGINE --> DB
    REPORT --> STORE[Local or S3-compatible storage]
    API --> EXT[Stripe / EPC lookup / address lookup]
```

The application is a single Next.js system with server-rendered/user-interface routes, API route handlers and shared domain modules. Business logic is separated into parsing, workflow-policy, costing, optimisation, report and storage boundaries.

## Core data model

```text
User
└── RecommendationSlot
    ├── Property
    ├── SlotPayment
    ├── EPC snapshot
    ├── Upload attempts
    ├── Property fingerprint and resets
    └── Assessment
        ├── Proposed improvements
        └── Generated reports
```

The slot is the main workflow boundary: it links ownership, a property, submitted evidence, assessment state, payment state and generated outputs.

## Technical stack

- Next.js 14 with the App Router
- React 18 and TypeScript
- PostgreSQL with Prisma ORM
- NextAuth.js and bcrypt-based credentials
- Tailwind CSS
- Fast XML Parser and PDF parsing
- `docx` for report generation
- Three.js for property visualisation
- Stripe checkout and webhooks
- S3-compatible object storage with a local development fallback
- Zod validation
- Vitest, TypeScript checking and ESLint
- Vercel deployment

## Engineering considerations

### Evidence cannot be trusted by default

Files can be incomplete, inconsistent or associated with the wrong property. The workflow records every upload attempt and applies identity and consistency checks before evidence can drive a report.

### The recommendation engine must remain explainable

The system keeps parsed evidence, cost assumptions, proposed measures and generated reports as separate concepts. This makes it possible to review how an output was derived and to revise individual assumptions.

### External services require defensive integration

Payment webhooks require idempotency. Address and EPC lookup services can be unavailable or return incomplete matches. Object storage must work differently in local and deployed environments without changing domain behaviour.

### Automation does not replace professional judgement

The application accelerates evidence handling and comparison. It does not guarantee regulatory compliance, future energy prices, installation suitability, exact costs or a resulting EPC rating.

## Testing and development quality

The private repository contains unit and smoke coverage for parsing, domain policy, assessor flows and recommendation behaviour, along with linting, TypeScript checking, build verification and release-readiness workflows. Coverage is not represented here as a percentage because it changes as the beta evolves.

The project also uses task-specific AI-agent instructions for database, API, engine, web, test, security and release work. Generated changes remain subject to code review and automated verification.

## Security and privacy

- Private source, assessment files, credentials and customer data are not included here.
- Assessment documents may contain addresses and other personal information and require appropriate retention and access controls.
- Authentication and slot ownership checks are enforced on server-side operations.
- Deployment secrets are held outside source control.
- The public beta should be used with synthetic or authorised demonstration data only.
- The application has not been presented as independently security-certified or penetration-tested.

## Screenshots and walkthrough

Screenshots will be added after the demonstration data and account state have been reviewed for privacy.

| Planned screenshot | Intended focus |
| --- | --- |
| Landing and sign-in | Product positioning and access flow |
| Assessor dashboard | Recommendation slots and assessment status |
| Evidence upload | XML/PDF ingestion and validation feedback |
| Improvement pathway | Measures, costs and target-band comparison |
| Property graphics | 2D editing and read-only 3D visualisation |
| DOCX report | Synthetic recommendation output |

## Beta limitations and roadmap

- Continue validating parser behaviour across a wider range of assessment exports.
- Expand browser-level coverage for the complete assessor journey.
- Refine route-level authorisation and operational documentation.
- Improve cost-data governance, versioning and regional assumptions.
- Continue developing visual property review tools.
- Add privacy-safe screenshots and a guided demonstration.
- Complete professional domain validation before any production claims.

## Repository scope and ownership

This repository intentionally contains documentation only. It does not grant access to the private commercial implementation or permission to reproduce it. No open-source licence is currently offered.

For a product walkthrough or professional enquiry, contact [jamesworkgooch@gmail.com](mailto:jamesworkgooch@gmail.com).
