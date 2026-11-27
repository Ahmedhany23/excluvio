# Excluvio

A full-stack online store built with Next.js. Excluvio brings product discovery, account management, shopping carts, wishlists, and Stripe-powered checkout together in one responsive storefront.

## Project preview

The catalog image below shows the real storefront UI with representative sample products. The other images are captured from the running app.

### Product catalog

![Excluvio product catalog with category and price filters](docs/screenshots/catalog.png)

### Create an account

![Excluvio sign-up page](docs/screenshots/signup.png)

### About page

![Excluvio about page](docs/screenshots/about.png)

## Features

- **Product discovery:** Browse product cards and detail pages, search by product name, and filter by category or price range.
- **Cart for guests and members:** Guests can shop immediately. Their cart is stored client-side; signed-in customers use a database-backed cart. Guest items are merged into the account after login.
- **Wishlists:** Save products for later and manage a personal wishlist.
- **Accounts:** Register, sign in, update account details, change passwords, and review previous orders.
- **Checkout and payments:** Enter billing details, review the order total, and complete payment through Stripe Elements.
- **Responsive storefront:** Browse the store across desktop and mobile layouts.

## Technology

| Area | Tools |
| --- | --- |
| Frontend | Next.js App Router, React, TypeScript |
| UI | Tailwind CSS, Ant Design |
| Client state and data | Zustand, TanStack Query |
| Authentication | NextAuth.js with the Prisma adapter |
| Data | MongoDB with Prisma |
| Payments | Stripe Elements and Stripe API |
| Quality | Jest, React Testing Library, Cypress |

## Getting started

### Requirements

- Node.js 20.9 or newer
- npm
- A MongoDB database
- Stripe API keys for checkout

### Set up locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env.local` file in the project root:

   ```env
   DATABASE_URL="mongodb+srv://<user>:<password>@<cluster>/<database>"
   NEXTAUTH_SECRET="<generated-secret>"
   NEXTAUTH_URL="http://localhost:3000"
   STRIPE_SECRET_KEY="sk_test_..."
   NEXT_PUBLIC_STRIPE_PUBLIC_KEY="pk_test_..."
   ```

   Use your MongoDB connection string and Stripe test keys. Generate a NextAuth secret with `openssl rand -base64 32`.

3. Generate the Prisma client:

   ```bash
   npx prisma generate
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

The storefront reads products from MongoDB. Add product records to the database to populate the catalog. Checkout also requires valid Stripe keys.

## Project layout

```text
app/          Pages, layouts, and API route handlers
components/   Shared layout and UI components
features/     Product, cart, checkout, account, and other feature modules
hooks/        Reusable client-side hooks
lib/          Shared utilities and Prisma client
prisma/       MongoDB data models
providers/    App-wide authentication and query providers
public/       Product imagery, icons, and static assets
```

Feature code is grouped by domain under `features/`, while `app/` handles routing and server endpoints.

## Useful commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma client and create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |
| `npm test` | Run Jest tests |
| `npx cypress open` | Open Cypress for browser testing |
| `npx cypress run` | Run Cypress tests headlessly |

The Cypress catalog and checkout flows need a MongoDB database containing products and the demo account. The checkout end-to-end flow covers checkout navigation and the success page; it does not submit a real Stripe payment.
