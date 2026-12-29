# Omari Consults — Real Estate Platform

A luxury, architectural real estate web platform built with **Next.js 16 (App Router)**, **TypeScript**, **Tailwind CSS v4**, and **GSAP + ScrollTrigger**.

Runs out of the box with **zero external database setup** using **local file storage** and a **passkey-protected Admin Portal** so you can upload property photos straight from your computer right away.

*(The optional Supabase SQL migration is kept in `supabase/migrations/001_initial_schema.sql` if you decide to connect Supabase later.)*

## Key Features

- **Public Website**: Cinematic `100dvh` hero with functional property search, live Featured Properties showcase (`All`, `For Sale`, `For Rent`, `For Lease`), Philosophy, Services, Why Choose Us, and CTA.
- **Advanced Property Search (`/properties`)**: Desktop filter sidebar + mobile drawer, multi-filter discovery, sorting, URL query persistence, pagination, and empty states.
- **Property Brochure Pages (`/properties/[slug]`)**: Fullscreen lightbox gallery, supplied-only specifications, structured description sections, WhatsApp/Call/Enquiry panel, similar properties, SEO metadata, and JSON-LD structured data.
- **Passkey-Protected Admin Portal (`/admin`)**:
  - **First-time setup**: Visit `/admin/login` to create your private passkey (minimum 8 characters).
  - **Security**: Passkey is hashed with `crypto.scryptSync` + random salt (never hardcoded in source code), protected with a signed `HttpOnly` session cookie, and verified on every admin route and API mutation.
  - **File Uploads**: Upload multiple JPEG/PNG/WebP/AVIF photos straight from your files (up to 5 MB each), reorder images, pick the main image, or delete images.
  - **Full CRUD**: Add, edit, preview, publish/unpublish, feature, and delete properties, plus manage client enquiries (`new`, `contacted`, `resolved`).
  - **Change Passkey (`/admin/settings`)**: Rotate your passkey anytime (invalidates older sessions).

## Local Storage Location

All runtime data is stored privately inside `web/.local-data/` (gitignored):

- `admin-auth.json` — salted `scrypt` passkey hash + HMAC session secret
- `properties.json` — property listings and metadata
- `enquiries.json` — submitted client enquiries
- `uploads/` — uploaded property photographs served safely via `/api/images/[filename]`

> **Forgot your passkey?** Delete `web/.local-data/admin-auth.json` and revisit `/admin/login` to set a new passkey without losing your listings or photos.

> **Vercel deployment note:** Serverless filesystems on Vercel are ephemeral. Local file mode is ideal for running and managing listings on your machine right now; before deploying publicly with live admin uploads on Vercel, switch back to Supabase (using `supabase/migrations/001_initial_schema.sql`) or another persistent object store.

## Scripts

Run inside `c:\Users\USER\Downloads\project\web`:

```powershell
npm.cmd run dev        # Start local dev server (http://localhost:3000)
npm.cmd run typecheck  # TypeScript check
npm.cmd run lint       # ESLint check
npm.cmd run build      # Production build
npm.cmd run start      # Run production build locally
```

## Contact Details

Edit placeholder phone, WhatsApp, email, office address, and social links in one place:

- `src/lib/site-config.ts`
