# Deploy Pharm to Vercel

This repository is a Flutter application configured for **Flutter Web** deployment on Vercel.

## What is already configured

- `vercel.json` is added to:
  - download Flutter in the Vercel build environment
  - run `flutter pub get`
  - build with `flutter build web --release`
  - publish the generated static output from `build/web`
  - rewrite all routes to `index.html` for SPA-style routing

## Deploy steps

1. Push your latest changes to GitHub.
2. Open [Vercel Dashboard](https://vercel.com/dashboard).
3. Click **Add New → Project**.
4. Import `dani-x240/Pharm-2`.
5. Keep defaults (the repo includes `vercel.json`).
6. Click **Deploy**.

## Verify deployment

- Open the generated `https://<project>.vercel.app` URL.
- Refresh and deep-link to an internal route to confirm route rewrites work.
- Confirm app loads assets/icons correctly.

## Notes

- First deploy can take longer because Flutter SDK is downloaded during build.
- Subsequent deployments are still straightforward: push to GitHub and Vercel redeploys automatically.
