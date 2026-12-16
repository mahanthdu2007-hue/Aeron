# Aeron

Aeron is a streetwear storefront where shoppers can browse a sample collection, save favorites, and try checkout in Indian rupees.

[Live demo](https://aeron-ruddy.vercel.app)

![Aeron streetwear storefront](docs/screenshot.png)

## What it does

- Keep different sizes and colors in separate cart rows, adjust quantities, and revisit the cart and wishlist after a reload.
- Filter the catalog by category and maximum price, sort by price, or show new arrivals first.
- Register and sign in with email and password to access an account page.
- Review shipping and the order total before opening Razorpay when configured. Shipping costs ₹99 below ₹1,499 and is free from ₹1,499.

## How it works

The [cart](src/store/cart.ts) merges quantities only when product ID, size, and color all match. Zustand persists the cart and [wishlist](src/store/wishlist.ts) in browser storage independently of sign-in.

[Registration](src/app/api/auth/register/route.ts) validates input with Zod and stores bcrypt password hashes in SQLite through Prisma. [NextAuth](src/lib/auth.ts) checks credentials and issues a JWT. The [route proxy](src/proxy.ts) requires a session for account pages and the admin role for admin pages.

[Checkout](src/app/checkout/page.tsx) sends the total to a [server route](src/app/api/checkout/create-order/route.ts) that converts rupees to paise and creates a Razorpay order. The [verification route](src/app/api/checkout/verify/route.ts) checks the payment signature with HMAC-SHA256. It attempts to save a paid order only for signed-in shoppers.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, Zustand, NextAuth, Prisma, SQLite, and Razorpay.

## Run it locally

Use Node.js 20.9 or later and npm. Set these variables in a local `.env` file at the repository root.

| Variables | Purpose |
| --- | --- |
| `DATABASE_URL` | Point Prisma at a fresh local SQLite file. |
| `NEXTAUTH_SECRET` | Sign authentication tokens. |
| `NEXT_PUBLIC_RAZORPAY_KEY_ID`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Optional for browsing. Use matching Razorpay test credentials for online checkout. |

```sh
npm ci
npx prisma db push
npm run dev
```

Open [localhost:3000](http://localhost:3000).

## Status and limitations

- **Catalog and admin** use hardcoded data. Every product detail URL shows the Void Oversized Tee. A fresh database has no matching products for the order items required by the [schema](prisma/schema.prisma), so saving an order can fail.
- **Online payments** use real Razorpay API calls. The server trusts client-supplied prices and amounts, and the saved total excludes shipping. Use test mode only.
- **Cash on delivery** has a checkout button but no API route. Both checkout paths clear the cart and show confirmation even if the final request returns an HTTP error.
- **Order history** always shows an empty state. The confirmation page is static and cannot prove that an order was saved.
