# Ever Restaurant — Netlify edition

This version is designed for **Netlify**. It no longer needs a continuously running Node.js server, SQLite, Render, Replit, or a separate database account.

## What changed

- Static restaurant website is served from `public/`.
- All reservation APIs run as one Netlify Function in `netlify/functions/api.mjs`.
- Reservations, booking-code indexes, time-slot locks and email logs persist in Netlify Blobs.
- Staff sessions use a signed, secure HTTP-only cookie, so they continue to work with serverless functions.
- Confirmed reservations use 30-minute slot locks to prevent overlapping confirmations.
- Email delivery is optional. Without SMTP settings, emails are stored as previews in the staff dashboard.

## Fastest deployment from GitHub

1. Extract the ZIP on your computer.
2. Upload the **contents of the extracted folder** to a GitHub repository. The first page of the repository must show:

   - `netlify.toml`
   - `package.json`
   - `public/`
   - `netlify/`
   - `.env.example`

   Do not upload only the ZIP file, and do not upload `.env`.

3. In Netlify, choose **Add new project → Import an existing project → GitHub**.
4. Select the repository. Netlify reads the build and functions settings from `netlify.toml`, so you should not need to type a build or start command.
5. Deploy the project.

After deployment:

- Customer website: `https://YOUR-SITE.netlify.app`
- Staff dashboard: `https://YOUR-SITE.netlify.app/staff`
- Customer request lookup: `https://YOUR-SITE.netlify.app/manage`

## Demo staff login

- Email: `manager@ever-demo.local`
- Password: `EverDemo2026!`

Change both before showing the staff dashboard publicly.

## Environment variables

In Netlify, open **Project configuration → Environment variables**, add the following, then redeploy:

### Required before real use

- `STAFF_EMAIL`
- `STAFF_PASSWORD`
- `SESSION_SECRET` — use a long random value
- `RESTAURANT_EMAIL`
- `RESTAURANT_PHONE`

### Optional restaurant settings

- `RESTAURANT_NAME` — default: `Ever Restaurant`
- `PRIVATE_AREA_NAME` — default: `Private Salon`
- `PRIVATE_AREA_CAPACITY` — default: `20`
- `RESERVATION_DURATION_MINUTES` — default: `150`
- `MAX_ADVANCE_DAYS` — default: `90`
- `RESTAURANT_TIME_ZONE` — default: `Africa/Casablanca`

### Optional real email delivery

- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_SECURE`
- `SMTP_USER`
- `SMTP_PASS`
- `EMAIL_FROM`

Until SMTP is configured, reservation emails are generated in **preview mode** and recorded under **Email activity** in the staff dashboard.

## Important production note

Netlify Blobs is appropriate for this demonstration and a small pilot. It is a lightweight key/value store rather than a relational reservation database. For a high-volume restaurant deployment with multiple rooms, many simultaneous staff members, payments or complex reporting, migrate the data layer to managed PostgreSQL.
