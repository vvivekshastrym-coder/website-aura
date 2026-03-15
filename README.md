This is a Next.js ecommerce platform with Prisma-backed authentication.

## Getting Started

Run the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Authentication

The app uses NextAuth with Prisma persistence.

Configured providers:
- Email/password credentials
- Google OAuth when `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are present
- GitHub OAuth when `GITHUB_ID` and `GITHUB_SECRET` are present
- Microsoft OAuth when Azure AD credentials are present

Google OAuth local callback URL:
- `http://localhost:3000/api/auth/callback/google`

See `GOOGLE_AUTH_SETUP.md` for the full setup steps.

## Admin Management

Admin pages are protected server-side.

- `/admin`, `/admin/products`, `/admin/products/new`, and `/admin/users` require an authenticated admin session
- `POST /api/products` only allows admins to create products
- `PATCH /api/admin/users/:id/role` only allows admins to grant or remove admin access
- `/setup-admin` can promote an existing account to admin when the correct `ADMIN_BOOTSTRAP_SECRET` is provided

Secret admin flow:
1. Set `ADMIN_BOOTSTRAP_SECRET` in `.env`
2. Sign in once with the account that should become admin
3. Open `/setup-admin`
4. Submit that email address and the bootstrap secret
5. Sign out and sign back in so the new admin role appears in session

## Database

Sync the Prisma schema with:

```bash
npx prisma db push
npx prisma generate
```

## Build

Create a production build with:

```bash
npm run build
```
