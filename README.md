# ELECTRIC SIDDHARTH — Portfolio Website

A responsive, static HTML portfolio for Electric Siddharth.

## Files

- `index.html` — complete website, styles and JavaScript
- `favicon.svg` — lightweight vector site icon
- `vercel.json` — Vercel static-site configuration

## Features

- Responsive desktop and mobile layouts
- Accessible mobile navigation and keyboard focus states
- Services, selected projects, skills, process and indicative packages
- GitHub profile and repository links
- Search and social-sharing metadata
- Contact form that prepares an email in the visitor's email app
- Reduced-motion support
- No package installation or build step required

## Contact form behavior

The contact form uses a `mailto:` link to prepare an email addressed to `electricsiddharth@gmail.com`. It does not submit data to a server or store visitor information. A backend form service would be needed for server-side submissions.

## Before publishing

1. Review the contact email and make sure it is the address you want visitors to use.
2. Confirm the indicative package prices are still appropriate.
3. Review the project descriptions and links to ensure they remain accurate.
4. If the production domain changes, update the canonical URL and Open Graph URL in `index.html`.

## Deploy with Vercel

This repository is already structured as a static site.

1. Import `ElectricSiddharth/-Electric-Siddharth-Portfolio` into Vercel, or use the existing Vercel project connected to this repository.
2. Use the **Other** framework preset if prompted.
3. No build command is required.
4. The project root is the repository root.
5. Deploy.

Vercel should automatically create a new deployment when changes are pushed to the connected production branch.
