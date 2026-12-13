# Medster Pharmacy

Medster Pharmacy is a digital pharmacy and healthcare-commerce platform built with React, Vite, Express, and Supabase. It brings product discovery, shopping, prescription workflows, order management, customer accounts, and pharmacy administration into one web application.

> **Project status:** Actively developed. Before handling real orders or patient information, verify the production environment, pharmacy operating procedures, payment configuration, and applicable regulatory requirements.

## What the platform includes

- Product catalogue with category browsing and product detail pages.
- Customer registration, authentication, and account management.
- Shopping cart, checkout, and order history.
- Prescription submission and administrative review workflows.
- Wishlist, reviews, and customer support pages.
- Order and payment status notifications.
- Administrative tools for products, orders, users, coupons, reports, settings, and audit logs.
- Backend API routes for commerce, authentication, notifications, prescriptions, and payment webhooks.

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | React 19, Vite, React Router |
| Styling and motion | CSS Modules, GSAP, Swiper |
| Backend | Node.js, Express |
| Data and authentication | Supabase |
| Validation | Zod |
| Payments and notifications | Provider integrations configured by the server |
| Email | Nodemailer |

## Requirements

- Node.js compatible with the installed Vite version
- npm
- A Supabase project
- Environment credentials for any enabled payment, email, or external service integrations

## Local development

1. Clone the repository:

   ```bash
   git clone https://github.com/WTiebebedigha22/Medster_Pharmacy.git
   cd Medster_Pharmacy
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a local `.env` file from `.env.example`. Populate only the credentials for services you have configured. Do not commit the resulting file.

4. Start the frontend:

   ```bash
   npm run dev
   ```

5. Start the API in another terminal:

   ```bash
   npm run dev:server
   ```

   Or start both processes with:

   ```bash
   npm run dev:all
   ```

The Vite development server runs on port 5173 by default; the API uses its configured server port.

## Quality checks

```bash
npm run lint
npm run build
npm run test:quick
```

Additional integration checks are available in the `scripts/` directory. Review their target environment before running database setup, seeding, or migration scripts.

## Deployment

- Configure frontend and backend environment variables independently.
- Deploy the Express API to a server/runtime that supports the required routes and scheduled jobs.
- Configure Supabase Row Level Security policies and database permissions before exposing data.
- Configure payment webhooks using the exact public API URL and verify signatures server-side.
- Set the frontend base path to match the actual hosting domain or subpath.
- Use HTTPS, secure cookies, rate limiting, request validation, and structured server-side logging.
- Run a production build and smoke-test authentication, product browsing, checkout, order status, prescription submission, and admin access.

## Security and responsible operation

Medster handles commerce and prescription-related workflows. Treat all customer and prescription information as sensitive:

- Never expose service-role keys, payment secrets, SMTP credentials, or private API keys in frontend code.
- Enforce authorization and role checks on the server, not only in the UI.
- Keep Row Level Security enabled and test policies with non-admin accounts.
- Validate uploaded files and restrict file size/type.
- Verify webhook signatures and make payment/order processing idempotent.
- Avoid storing unnecessary personal or health information.
- Do not use demo or sample data as evidence of real pharmacy accreditation, clinical endorsement, or customer outcomes.

## Repository layout

```text
src/       React application, pages, components and contexts
server/    Express API, middleware, routes and services
scripts/   Development, setup and verification utilities
public/    Static assets served by Vite
images/    Project image assets
```

## Contributing

Work in focused branches, preserve existing workflows, and include tests for new business logic. Document schema changes, environment variables, and operational steps in the same pull request.

## Licence

No open-source licence is specified in this repository. All rights remain with the respective rights holder unless a licence is added.
