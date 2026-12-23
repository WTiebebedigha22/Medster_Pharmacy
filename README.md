<div align="center">

# Medster Pharmacy

**A digital pharmacy shopping experience.**

[Website](https://medsterpharmacy.com.ng) · [GitHub repository](https://github.com/WTiebebedigha22/Medster_Pharmacy)

![React](https://img.shields.io/badge/React-UI-61DAFB?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite-Build%20tool-646CFF?style=flat-square&logo=vite)
![Supabase](https://img.shields.io/badge/Supabase-Backend-3FCF8E?style=flat-square&logo=supabase)

</div>

## Overview

Medster Pharmacy is a web-based pharmacy commerce project. It provides a customer-facing experience for discovering pharmacy products and navigating shopping and service information.

The repository contains the React application and its supporting frontend configuration. Supabase is used for the backend integration.

## Technology

- React
- Vite
- JavaScript
- Supabase
- CSS and responsive UI components

## Getting started

### Requirements

- Node.js (use an active LTS release)
- npm

### Install dependencies

```bash
git clone https://github.com/WTiebebedigha22/Medster_Pharmacy.git
cd Medster_Pharmacy
npm install
npm run dev
```

Create a production build:

```bash
npm run build
npm run preview
```

## Environment configuration

Configure the Supabase project URL and public client key using the environment variable names referenced by the application. Only publishable client-side values should use a `VITE_` prefix. Never expose a Supabase service-role key, database password or other privileged secret in browser code or Git history.

## Security and privacy

- Enforce access rules in Supabase Row Level Security policies, not only in the frontend.
- Protect account, order and checkout routes from unauthorised access.
- Avoid exposing personal or transaction data in public queries.
- Keep payment processing and prescription-related workflows aligned with applicable legal and provider requirements.

## Validation

Run the scripts available in `package.json` before submitting changes. At minimum, verify the production build with `npm run build`.

## Deployment

The repository is configured for a custom domain at `medsterpharmacy.com.ng`. Confirm the active hosting deployment and DNS configuration before treating the public URL as operational.

## License

See the repository's license file, if present, for reuse and distribution terms.
