# SIA Miscreants public website

Static company website for Apple Developer Organization verification.

## Company details on the site

- Legal name: SIA Miscreants
- Registration number: 40203737964
- Registered address: Rīga, Bikstu iela 6 - 53A, LV-1058, Latvia
- Contact email: info@miscreants.art
- Product in development: MisPlay.Fun

## Local preview

Open `index.html` directly in a browser, or run a local static server:

```sh
npm install
npm run dev
```

## Deploy to Vercel

1. Import this repository in Vercel.
2. Use the default static site settings.
3. Set the production domain to `miscreants.art`.
4. Confirm HTTPS is active after DNS propagation.

## Deploy to Netlify

1. Import this repository in Netlify.
2. Use `.` as the publish directory.
3. Leave the build command empty.
4. Set the production domain to `miscreants.art`.
5. Confirm HTTPS is active after DNS propagation.

## Apple verification checklist

- The site opens publicly without login.
- HTTPS works on the production domain.
- The production domain shows this website instead of a default domain page.
- The homepage clearly shows SIA Miscreants.
- The registration number is visible: 40203737964.
- The registered address is visible: Rīga, Bikstu iela 6 - 53A, LV-1058, Latvia.
- The domain email is visible: info@miscreants.art.
- The footer includes legal entity details.
- The site does not use empty placeholder launch language.

## Updating company data

If D-U-N-S, Latvian registry, or domain email data differs, update the same value in:

- `index.html`
- `privacy.html`
- `terms.html`
- `README.md`
