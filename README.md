# Saltmarsh Coffee site

A single static page: `index.html`. No framework and no build step.

All names, prices, hours, the address, email and phone number are made up. Replace them before going live.

## Run locally

```
npm run dev
```

This runs `npx serve .`. Open the address it prints.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose Add New, then Project, and import the repository.
3. Set Framework Preset to **Other**.
4. Leave Build Command and Output Directory empty.
5. Deploy.

`vercel.json` turns on clean URLs and adds basic security headers.

## What to edit in `index.html`

- **Menu:** the `MENU` object near the top of the script. Each item is `[name, price, description]`, grouped under `coffee`, `lunch` and `bakes`. Tab names are in `LABELS`.
- **Hours:** the `H` array. It is indexed by day with Sunday as 0, and each entry is `[openMinutes, closeMinutes]` counted from midnight. For example, 7:00am to 5:00pm is `[7 * 60, 17 * 60]`. The open-now badge and the highlighted row both read from it.
- **Find us:** the section with `id="visit"`. Change the address, email and phone, and the walk-in or group note. Update the footer address too.
