# Pharmacy UI

Pharmacy UI is a React + Vite dashboard for pharmacy operations. It includes pages for inventory, products, sales, purchases, suppliers, customers, staff, reports, finance, and profile/settings, with Prisma configured for PostgreSQL-backed user and pharmacist data.

## Stack

- React 19
- Vite 8
- React Router DOM 7
- Tailwind CSS
- Bootstrap / React Bootstrap
- Prisma ORM
- PostgreSQL

## Features

- Dashboard-style pharmacy management interface
- Product, stock, sales, purchase, supplier, customer, and staff pages
- Finance and reporting views
- Centralized role permissions in [`src/utils/permissions.js`](C:/Users/USER/pharmacy-ui/src/utils/permissions.js)
- Role guard middleware in [`src/middleware/roleGuard.js`](C:/Users/USER/pharmacy-ui/src/middleware/roleGuard.js)
- Prisma schema for `User` and `Pharmacist`
- Seed script with default test users

## Project Structure

```text
src/
  components/
    layout/
    modals/
    ui/
  middleware/
  pages/
  utils/
prisma/
  migrations/
  schema.prisma
  seed.ts
```

## Routes

Main frontend routes are defined in [`src/App.jsx`](C:/Users/USER/pharmacy-ui/src/App.jsx).

- `/`
- `/dashboard`
- `/inventory`
- `/products`
- `/products/add`
- `/sales`
- `/purchases`
- `/customers`
- `/suppliers`
- `/reports`
- `/stock`
- `/staff`
- `/finance`
- `/finance/incomes`
- `/finance/expenses`
- `/finance/tax`
- `/profile`
- `/settings`

## Database

Prisma uses PostgreSQL via the `DATABASE_URL` environment variable.

Example:

```env
DATABASE_URL="postgresql://postgres:your-password@localhost:5432/pharmaos?schema=public"
```

Current Prisma models:

- `User`
- `Pharmacist`

Current user roles:

- `SUPER_ADMIN`
- `MANAGER`
- `DISPATCH`
- `ADMIN`
- `FINANCE`
- `RECEIVING_BAY`
- `RIDER`
- `PHARMACIST`

## Seeded Accounts

The seed script in [`prisma/seed.ts`](C:/Users/USER/pharmacy-ui/prisma/seed.ts) creates test users for the roles above, including pharmacist records. The default seeded password is:

```text
password123
```

Example seeded emails:

- `super1@pharmaos.com`
- `admin1@pharmaos.com`
- `finance@pharmaos.com`
- `manager@pharmaos.com`
- `pharmacist.active@pharmaos.com`

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Create a `.env` file and set `DATABASE_URL`.

3. Apply migrations:

```bash
npx prisma migrate deploy
```

For local development, you can also use:

```bash
npx prisma migrate dev
```

4. Seed the database:

```bash
npx prisma db seed
```

5. Start the frontend:

```bash
npm run dev
```

## Available Scripts

- `npm run dev` starts the Vite dev server
- `npm run build` creates a production build
- `npm run preview` previews the production build locally
- `npm run lint` runs ESLint
- `npx prisma validate` validates the Prisma schema
- `npx prisma migrate status` checks whether the database schema is up to date
- `npx prisma db seed` seeds test data

## Permissions

Role access groups are centralized in [`src/utils/permissions.js`](C:/Users/USER/pharmacy-ui/src/utils/permissions.js). Current mappings include:

- `PRODUCTS`: `ADMIN`, `SUPER_ADMIN`
- `ORDERS`: `ADMIN`, `SUPER_ADMIN`, `PHARMACIST`
- `TRANSACTIONS`: `FINANCE`, `ADMIN`, `SUPER_ADMIN`
- `ANALYTICS`: `FINANCE`, `MANAGER`, `ADMIN`, `SUPER_ADMIN`
- `POS`: `PHARMACIST`, `SUPER_ADMIN`
- `USERS`: `SUPER_ADMIN`
- `ROLES`: `SUPER_ADMIN`

## Verification Status

The project was checked locally on April 9, 2026 with these results:

- `npm run lint`: passed
- `npm run build`: passed
- `npx prisma validate`: passed
- `npx prisma migrate status`: database schema up to date
- `npx prisma db seed`: passed

## Notes

- The Prisma seed is idempotent for the current seeded pharmacist users, so rerunning it should not fail on duplicate emails.
- Prisma currently shows a deprecation warning because `package.json#prisma` is still present alongside `prisma.config.ts`. The app still works, but this should be cleaned up before Prisma 7.
