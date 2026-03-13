# Tulos - E-commerce Platform

A modern e-commerce application built with Next.js, Sanity CMS, Stripe, and Clerk.

## 🚀 Tech Stack

- **Framework**: [Next.js 15+](https://nextjs.org/) (App Router)
- **CMS**: [Sanity.io](https://www.sanity.io/)
- **Authentication**: [Clerk](https://clerk.com/)
- **Payments**: [Stripe](https://stripe.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **State Management**: [Zustand](https://github.com/pmndrs/zustand)
- **UI Components**: [Radix UI](https://www.radix-ui.com/) & [Lucide React](https://lucide.dev/)
- **Animations**: [Motion](https://motion.dev/)

## 📋 Requirements

- [Node.js](https://nodejs.org/) (v20+)
- [pnpm](https://pnpm.io/) (v9+)
- Accounts for Sanity, Stripe, and Clerk

## 🛠️ Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd tulos
   ```

2. **Install dependencies**:
   ```bash
   pnpm install
   ```

3. **Environment Variables**:
   Create a `.env.local` file in the root directory and add the following variables:

   ```env
   # Clerk Authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_publishable_key
   CLERK_SECRET_KEY=your_secret_key
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

   # Sanity CMS
   NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id
   NEXT_PUBLIC_SANITY_DATASET=your_dataset
   NEXT_PUBLIC_SANITY_API_VERSION=2025-05-13
   SANITY_API_TOKEN=your_backend_token
   SANITY_API_READ_TOKEN=your_read_token

   # Stripe Payments
   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_WEBHOOK_KEY=your_stripe_webhook_secret
   NEXT_PUBLIC_BASE_URL=http://localhost:3000
   ```

4. **Run the development server**:
   ```bash
   pnpm dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to see the application.

## 📜 Scripts

- `pnpm dev`: Starts the development server with Turbopack.
- `pnpm build`: Builds the application for production.
- `pnpm start`: Starts the production server.
- `pnpm lint`: Runs ESLint for code quality checks.
- `pnpm typegen`: Extracts Sanity schema and generates TypeScript types.

## 📁 Project Structure

- `actions/`: Server actions for Stripe checkout and logic.
- `app/`: Next.js App Router (pages, layouts, and API routes).
  - `(client)/`: Main application routes (cart, orders, product, etc.).
  - `studio/`: Sanity Studio embedded route.
- `components/`: Reusable UI components.
- `constants/`: Application constants and static data.
- `hooks/`: Custom React hooks.
- `lib/`: Utility functions and library configurations (Stripe, etc.).
- `sanity/`: Sanity schema definitions and client configurations.
- `public/`: Static assets (images, logos).
- `store.ts`: Zustand store for global state management.

## 🧪 Tests

- TODO: Add unit and integration tests (e.g., Vitest, Playwright).

## 📄 License

- TODO: Add license information.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
