# Derbyshire Fire & Safety website

Website for Derbyshire Fire & Safety: fire hydrant testing, lightning conductor testing, thermal imaging, electrical equipment testing, underground leak detection and drawing office services for industrial, commercial, educational and healthcare premises across Derbyshire and the eight surrounding counties. A Hargreaves Utility Group company. It replaces the WordPress site at derbyshirefireandsafety.org.uk.

Built with [Eleventy](https://www.11ty.dev/) from the Coastline Safety Services design system (in the `hargreaves-coastline` repository, `design-system/`): the same layout, components and class names, with the colours of the Derbyshire Fire & Safety crest and its own content.

- Preview (GitHub Pages): https://brassmonkeyman.github.io/hargreaves-derbyshire/
- Live site: https://derbyshirefireandsafety.org.uk/ (not connected yet: see "Going live" below)

## How changes are made

Nothing goes straight to `main`. Every change follows the same steps:

1. The change is made on its own branch.
2. The branch is pushed and a **pull request** is opened against `main`.
3. You review the pull request on GitHub and tick the checklist.
4. You press **Merge**. The **Build and deploy** workflow builds the site and publishes it to GitHub Pages (and, once connected, to the live server) within a minute or two.

To reject a change, close the pull request without merging.

## Where things are

| File | What it is |
| --- | --- |
| `src/_includes/layouts/base.njk` | **Shared layout**: page head, header and menu, footer, scripts |
| `src/_data/site.json` | **Shared details**: company name, phone, email, address, logo, menu items, accreditation logos, group line |
| `src/index.html` | Home page |
| `src/fire-hydrant-testing.html` | Fire hydrant testing, signage and remedial works |
| `src/underground-leak-detection.html` | Underground leak detection and gas leakage surveys |
| `src/lightning-conductor-testing.html` | Lightning conductor and earth electrode testing |
| `src/thermal-imaging.html` | Thermographic inspection |
| `src/electrical-equipment-testing.html` | Electrical equipment testing (formerly PAT testing) |
| `src/drawing-office.html` | Drawing office, CAD and utility mapping |
| `src/about-contact.html` | About and contact, with the enquiry form |
| `src/privacy-policy.html` | Privacy policy (linked from the footer and the form) |
| `src/styles.css` | All styling. The colours are at the top; everything else matches the design system |
| `src/menu.js` | Phone and tablet menu (hamburger button, up to 1240px wide: the eight-item menu needs a wide screen) |
| `src/form.js`, `src/contact.php` | Contact form: sends without leaving the page; `contact.php` emails enquiries to info@derbyshirefireandsafety.org.uk (needs PHP on the server) |
| `src/images/` | Logo, photos, accreditation logos and the group emblem |
| `src/favicon.ico`, `src/icon-*.png`, `src/apple-touch-icon.png` | Browser tab and home-screen icons |

### Colours

The crest's crimson, black and gold. Set once at the top of `src/styles.css`:

| Variable | Value | Use |
| --- | --- | --- |
| `--brand` | #c80c28 | Crest crimson, sampled from the crest. Card edges, ticks, underlines (5.9:1 on white) |
| `--brand-dark` | #b00a24 | Links and buttons (7.2:1 on white) |
| `--brand-deep` | #6e0716 | The dark end of the home banner |
| `--brand-light` | #f8c800 | Crest gold: buttons and focus rings on dark grounds (black text 10:1) |
| `--charcoal` | #222222 | Crest black: headings, menu, dark bands |

The logo is the company crest (the grey star with the D-F-A-S quarters in red and gold) with "DERBYSHIRE" in black and "FIRE & SAFETY" in crimson beside it, shown 64px tall in the header (44px on phones). The crest comes from the banner on the old site; the name is set in Segoe UI Black. The favicon is the crest on its own.

The home page photo is the company's own pick-up truck, and the test-label photo on the Electrical Equipment Testing page, both from the old site. The other photos are the same as on the SES Utilities site.

## Previewing on your computer (optional)

Needs [Node.js](https://nodejs.org/). In this folder run `npm install`, then `npm start`, and open the address it prints. If you install or update packages on Windows, run `npm prune` before committing `package-lock.json`.

## Going live on derbyshirefireandsafety.org.uk

The workflow already contains the FTP upload to a live server, but it does nothing until the server details are added. See `docs/deploy.md`: add the `FTP_SERVER`, `FTP_USERNAME` and `FTP_PASSWORD` secrets for the derbyshirefireandsafety.org.uk hosting, do a dry run, then deploy. **The first real deploy replaces the current derbyshirefireandsafety.org.uk homepage.**

## Still to confirm

- Phone 01332 498138 (from the old site's pages). The banner image on the old site shows 08701 999403 and 07399 548117, which look out of date, so they are not used.
- The privacy policy has been updated from the old Data Protection Act 1998 wording to current UK law, in plain terms. Have it checked before going live.
