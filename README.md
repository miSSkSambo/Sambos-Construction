<div align="center">

# Sambo's Construction

### Constructing Spaces. Creating Lasting Value.

![Sambo's Construction company logo](public/sambos-logo.png)

A modern, responsive website for a residential construction and home-improvement company based in Soshanguve, Pretoria, South Africa.

<p>
  <img src="https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white" alt="React Router 6">
  <img src="https://img.shields.io/badge/Netlify-Ready-00C7B7?logo=netlify&logoColor=white" alt="Netlify ready">
</p>
<p>
  <img src="https://img.shields.io/badge/Responsive-Desktop%20%7C%20Tablet%20%7C%20Mobile-2E8B57" alt="Responsive design">
  <img src="https://img.shields.io/badge/Status-Development-orange" alt="Development status">
  <img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="Proprietary license">
</p>

**Residential Construction · Swimming Pools · Landscaping · Renovations · Home Improvements**

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Company Information](#company-information)
- [Website Features](#website-features)
- [Services Presented](#services-presented)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Commands](#available-commands)
- [Website Pages and Routes](#website-pages-and-routes)
- [Quotation Enquiry Form](#quotation-enquiry-form)
- [Branding and Content Updates](#branding-and-content-updates)
- [Images and Gallery Content](#images-and-gallery-content)
- [SEO and Search Engine Setup](#seo-and-search-engine-setup)
- [Deployment to Netlify](#deployment-to-netlify)
- [Pre-Launch Checklist](#pre-launch-checklist)
- [Troubleshooting](#troubleshooting)
- [Support and Contact](#support-and-contact)
- [License](#license)

---

## Project Overview

The **Sambo's Construction** website is a responsive, multi-page business website designed to introduce the company, present its residential services, showcase design inspiration and make it easy for prospective customers to request quotations.

The website uses the company's navy-blue and orange identity, supported by white space, charcoal text and a clean, contemporary layout. It is designed to work across desktop computers, tablets and mobile devices.

The website is built with React, TypeScript and Vite, with React Router handling page navigation. It is configured for static production deployment on Netlify.

> **Project objective:** Establish a professional online presence for Sambo's Construction and provide a clear route for potential customers to explore services and submit project enquiries.

## Company Information

| Detail | Information |
|---|---|
| Business name | Sambo's Construction |
| Tagline | Constructing Spaces. Creating Lasting Value. |
| Business focus | Residential construction and home improvement |
| Location | Soshanguve Block GG, Pretoria, Gauteng, South Africa |
| Telephone | +27 83 550 6662 |
| Telephone | +27 69 232 1963 |
| WhatsApp | +27 83 550 6662 |
| WhatsApp link | [Chat on WhatsApp](https://wa.me/27835506662) |
| Email | To be confirmed and added before launch |

### Brand direction

The interface uses the following visual direction:

- **Navy blue:** Primary brand colour, navigation and footer.
- **Orange / gold:** Calls to action, highlights and interactive accents.
- **White:** Main page backgrounds, logo background and content areas.
- **Charcoal / grey:** Supporting text, borders and secondary details.

The supplied company logo is stored in `public/sambos-logo.png` and is used in the website header and footer.

## Website Features

- Responsive navigation with mobile menu.
- Home page introducing the company and its residential focus.
- About page covering the company, mission, vision and values.
- Detailed services page with dedicated service sections.
- Project and gallery page with category filters.
- Contact page with company contact information.
- Project quotation enquiry form.
- WhatsApp contact shortcut.
- Click-to-call telephone links.
- Responsive layouts for common screen sizes.
- SEO title and description metadata.
- `robots.txt` and sitemap files.
- Netlify configuration for build and client-side route handling.
- Custom footer with the full-colour company logo.

## Services Presented

The website currently presents eight residential service divisions.

| Service | Website coverage |
|---|---|
| House Construction | New residential homes, foundations, brickwork, roofing, extensions, garages and boundary walls |
| Architectural Plans & Design | Residential floor plans, 3D concepts, exterior concepts and building-plan coordination |
| Swimming Pool Construction | Pool construction, pool renovations, paving, filtration, lighting and poolside areas |
| Electrical & Plumbing | Residential electrical work, lighting, distribution boards, plumbing, geysers and drainage |
| Roofing & Interior Finishing | Roofing, ceilings, waterproofing, tiling, flooring, painting and interior improvements |
| Solar & Energy Solutions | Solar panels, inverters, battery storage, backup power and system upgrades |
| Landscaping & Garden Design | Lawns, palm trees, flowers, shrubs, garden beds, pathways, irrigation and outdoor features |
| Paving & Pavement Installation | Driveways, interlocking brick paving, concrete paving, pedestrian pavements, footpaths, patios, pool surrounds, kerbs and paving repairs |

Service descriptions are website content and should be checked against the company's actual service offering before publication. Regulated or specialist work must be carried out and certified by appropriately qualified or registered professionals where required.

## Technology Stack

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| TypeScript 5 | Static typing and maintainable application code |
| Vite 6 | Development server and production build tool |
| React Router DOM 6 | Client-side page routing |
| Lucide React | Interface icons |
| CSS | Responsive styling and visual design |
| Netlify | Static hosting and form handling |

### Main dependencies

The project dependencies are managed in `package.json`. Use `npm install` to install the versions resolved by the project lockfile.

## Project Structure

```text
sambos-construction-website/
│
├── public/
│   ├── sambos-logo.png       # Company logo used on the website
│   ├── paving-driveway.png    # Dedicated paving service image
│   ├── robots.txt            # Search engine crawling instructions
│   └── sitemap.xml           # Sitemap for search engines
│
├── src/
│   ├── App.tsx               # Main application, pages, navigation and content
│   ├── main.tsx              # React application entry point
│   ├── styles.css            # Global styles and responsive layouts
│   └── vite-env.d.ts         # Vite type declarations (if present)
│
├── index.html                # HTML entry point and site metadata
├── netlify.toml              # Netlify build, routing and header configuration
├── package.json              # Project dependencies and scripts
├── package-lock.json         # Locked dependency versions
├── tsconfig.json             # TypeScript compiler configuration
├── vite.config.ts            # Vite configuration
└── README.md                 # Project documentation
```

> The `node_modules/` and `dist/` directories are generated locally. They should not normally be committed to source control.

## Getting Started

### 1. Requirements

Install the following before working on the project:

- [Node.js](https://nodejs.org/) — use a current LTS release.
- npm — included with Node.js.
- [Visual Studio Code](https://code.visualstudio.com/) or another code editor.
- Git, if you intend to manage the project through a repository.

Check that Node.js and npm are available:

```bash
node --version
npm --version
```

### 2. Open the project directory

Open the folder containing `package.json` in Visual Studio Code.

For example, in PowerShell:

```powershell
cd "C:\Users\YOUR-USER\Downloads\sambos-construction-website"
```

Replace `YOUR-USER` with the relevant Windows account folder.

**Important:** Run npm commands from the project root — the directory containing `package.json`. Running them from the parent directory will produce a `package.json not found` error.

### 3. Install dependencies

```bash
npm install
```

This installs React, React Router, Lucide React, Vite, TypeScript and the project's other dependencies.

### 4. Start the development server

```bash
npm run dev
```

Vite will display a local development address, usually:

```text
http://localhost:5173/
```

Open the displayed address in your browser. Keep the terminal open while using the development server.

### 5. Stop the development server

Press:

```text
Ctrl + C
```

in the terminal running Vite.

## Available Commands

| Command | Description |
|---|---|
| `npm install` | Installs project dependencies |
| `npm run dev` | Starts the local development server |
| `npm run build` | Runs TypeScript checks and creates the production build |
| `npm run preview` | Serves the production build locally for review |

The production website is generated in the `dist/` directory.

Run a production build before deploying:

```bash
npm run build
```

A successful build should finish without TypeScript or Vite compilation errors.

## Website Pages and Routes

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Company introduction, key services and calls to action |
| About Us | `/about` | Company overview, mission, vision and values |
| Our Services | `/services` | Detailed descriptions of the seven service divisions |
| Projects / Gallery | `/projects` | Filterable visual reference gallery |
| Contact Us | `/contact` | Contact details and quotation enquiry form |
| Enquiry confirmation | `/thank-you.html` | Confirmation page after a successful form submission |

The site uses React Router. The Netlify redirect configuration supports direct access to client-side routes after deployment.

## Quotation Enquiry Form

The Contact Us page includes a project enquiry form configured for **Netlify Forms**.

### Form fields

- Full name
- Contact number
- Email address
- Project location
- Service required
- Project description
- Estimated budget
- Preferred start date
- Optional reference-image attachments
- Preferred contact method

### Netlify Forms setup

1. Deploy the website to Netlify.
2. Confirm that form detection is enabled in the site's settings.
3. Trigger a new production deployment after any form markup changes.
4. Open the site's Forms area in Netlify.
5. Confirm that the `quotation` form has been detected.
6. Submit a test enquiry from the deployed Contact Us page.
7. Confirm that the test submission appears in Netlify Forms.
8. Configure email notifications or other supported form notifications.

The project includes a matching hidden form declaration in `index.html` to help Netlify detect the form during the build.

**Important form considerations**

- Form submissions must be tested on the deployed Netlify site; local Vite development does not reproduce Netlify Forms processing.
- Confirm the deployed form's file-upload behaviour and the limits applicable to the selected Netlify plan.
- Configure notification recipients in Netlify.
- Add a suitable privacy notice and explain how enquiry information is used.
- Do not collect information that is unnecessary for responding to a customer enquiry.

## Branding and Content Updates

### Replace the company logo

The current logo is stored at:

```text
public/sambos-logo.png
```

To replace it, use the approved company logo and retain the same filename, or update the image references in `src/App.tsx`.

The footer logo is intentionally displayed in full colour on a white background so that it remains visible against the dark navy footer.

### Update telephone numbers and address

The company contact information is maintained in `src/App.tsx`.

Current details:

```text
Soshanguve Block GG, Pretoria, Gauteng, South Africa

+27 83 550 6662
+27 69 232 1963

WhatsApp: +27 83 550 6662
```

When changing telephone numbers, update both the visible text and the corresponding `tel:` links. If the WhatsApp number changes, update the `wa.me` link as well.

### Update the company email

The business email address has not yet been supplied. Replace the placeholder text in the footer and contact page once the official company email address is confirmed.

### Update social media links

Facebook and Instagram links are intentionally not displayed in the current footer. Add them only when the official company profile URLs are available and the business wants them included.

### Update service content

Service information and page content are currently maintained in `src/App.tsx`. Review the descriptions, service lists and claims before publishing changes.

## Images and Gallery Content

The website uses image URLs from Unsplash for visual presentation and design inspiration.

The gallery currently contains illustrative reference images. They must not be represented as completed Sambo's Construction projects.

Before launch:

1. Obtain approved photographs of the company's actual work.
2. Organise photographs by service or project.
3. Use appropriately sized, compressed images.
4. Add descriptive alternative text.
5. Obtain permission to publish photographs where required.
6. Replace illustrative gallery images with genuine project photographs as they become available.

The paving service uses a dedicated generated driveway-paving illustration stored locally at `public/paving-driveway.png`. It is a visual concept, not a representation of a completed Sambo's Construction project. The current gallery includes a notice explaining that the images are illustrative references, not completed company projects.

## SEO and Search Engine Setup

The project includes basic SEO configuration:

- Page title and description metadata in `index.html`.
- Dynamic document titles in the React application.
- `public/robots.txt`.
- `public/sitemap.xml`.

### Before launch

Replace the placeholder domain:

```text
https://YOUR-DOMAIN.co.za
```

in both `public/robots.txt` and `public/sitemap.xml` with the final verified website domain.

Also review:

- Page titles and descriptions.
- Company name and service terminology.
- Social sharing metadata.
- Image alternative text.
- Canonical domain and HTTPS configuration.
- Google Search Console verification and sitemap submission.

The current configuration is a starting point. Search engine indexing and rankings are not guaranteed.

## Deployment to Netlify

The project includes a `netlify.toml` file with the production build settings.

### Deployment settings

| Setting | Value |
|---|---|
| Build command | `npm run build` |
| Publish directory | `dist` |
| Framework | Vite / React static site |
| Redirect handling | Netlify SPA rewrite |

### Option A — Deploy using GitHub

1. Create a GitHub repository for the project.
2. Commit and push the website source code.
3. Sign in to [Netlify](https://www.netlify.com/).
4. Choose **Add new site → Import an existing project**.
5. Connect GitHub and select the repository.
6. Confirm the build command is `npm run build`.
7. Confirm the publish directory is `dist`.
8. Deploy the site.
9. Open the generated Netlify URL and test all pages.

The included `netlify.toml` already declares the build command and publish directory.

### Option B — Deploy manually

1. Build the website locally:

   ```bash
   npm run build
   ```

2. Open the `dist/` directory.
3. Sign in to Netlify.
4. Use Netlify's manual deployment workflow to upload the generated production output.
5. Open the deployment URL and test the website.

For ongoing updates, Git-based deployment is recommended because changes can be tracked and deployed from the repository.

### Connect a custom domain

Once a domain has been registered:

1. Open the site's domain management settings in Netlify.
2. Add the registered domain.
3. Follow Netlify's DNS instructions at the domain registrar.
4. Confirm DNS propagation.
5. Enable and verify HTTPS.
6. Update the sitemap and robots file to use the final domain.
7. Test both the root domain and the `www` version if configured.

Domain availability and registration must be checked separately.

## Pre-Launch Checklist

Use this checklist before making the website public.

### Company information

- [ ] Confirm the registered business name and public-facing company name.
- [ ] Confirm the final business address and spelling.
- [ ] Confirm both telephone numbers.
- [ ] Confirm the official company email address.
- [ ] Confirm the official WhatsApp contact.
- [ ] Add business hours if they are to be published.

### Website content

- [ ] Review all service descriptions.
- [ ] Confirm that all advertised services are offered by the business.
- [ ] Replace illustrative gallery images with genuine project photographs where available.
- [ ] Confirm permission to use all photographs and brand assets.
- [ ] Review spelling, grammar and contact details.
- [ ] Add a privacy policy and appropriate privacy notice.

### Technical checks

- [ ] Run `npm install`.
- [ ] Run `npm run build`.
- [ ] Test all navigation links.
- [ ] Test all page routes directly in the browser.
- [ ] Test the mobile layout.
- [ ] Test telephone and WhatsApp links.
- [ ] Submit a test quotation enquiry on the deployed site.
- [ ] Confirm Netlify Forms detection and notifications.
- [ ] Check image loading and page performance.
- [ ] Replace the placeholder domain in the sitemap and robots file.
- [ ] Confirm HTTPS is enabled.

### Launch

- [ ] Connect the final domain.
- [ ] Verify the domain and HTTPS.
- [ ] Submit the sitemap to Google Search Console.
- [ ] Test the live website on desktop and mobile.
- [ ] Keep a copy of the final source code and deployment details.

## Troubleshooting

### `npm` cannot find `package.json`

**Cause:** The terminal is not in the project root.

**Solution:** Change directory to the folder containing `package.json`:

```powershell
cd "C:\path\to\sambos-construction-website"
```

Then run:

```bash
npm install
```

### `'vite' is not recognized`

**Cause:** Project dependencies have not been installed in the current project folder, or the terminal is using a different folder.

**Solution:**

```bash
npm install
npm run dev
```

Confirm that the current folder contains `package.json` and that `node_modules` has been created.

### TypeScript cannot find React

**Cause:** React or its type declarations are missing, or the editor is using stale TypeScript diagnostics.

**Solution:**

```bash
npm install
```

If necessary, confirm that the React packages and type declarations listed in `package.json` are installed. In VS Code, run **TypeScript: Restart TS Server** from the Command Palette.

### A page displays a blank screen

**Checks:**

1. Inspect the browser developer console.
2. Check the terminal for Vite errors.
3. Confirm the relevant route exists in `src/App.tsx`.
4. Confirm that imports and file paths use the correct spelling and capitalisation.

### Netlify returns a 404 on a page refresh

Confirm that the deployed site uses the included `netlify.toml` SPA redirect configuration and that the latest deployment completed successfully.

### Quotation form does not submit

Check that:

- The site is deployed on Netlify.
- Form detection is enabled.
- The `quotation` form is detected in Netlify.
- The form name matches `quotation`.
- A new deployment was made after form changes.
- The browser console and Netlify form submissions do not show errors.

---

## Support and Contact

**Sambo's Construction**

Soshanguve Block GG, Pretoria, Gauteng, South Africa

- **Telephone:** +27 83 550 6662
- **Telephone:** +27 69 232 1963
- **WhatsApp:** [Chat with Sambo's Construction](https://wa.me/27835506662)
- **Email:** To be confirmed

**Tagline:** Constructing Spaces. Creating Lasting Value.

---

## License

This project has been prepared for Sambo's Construction. The website source code, company branding and supplied logo should be treated as proprietary business materials unless the company authorises other use.

Third-party libraries, fonts, icons and photographs remain subject to their respective licences and terms of use. Review image usage rights before production publication.

---

<div align="center">

**Sambo's Construction**

*Constructing Spaces. Creating Lasting Value.*

</div>
