# Portfolio

Professional QA portfolio of **Dharmesh Katariya**, Senior QA Engineer / QA Lead.
Manual, Automation, API and AI-assisted QA for SharePoint Online and Microsoft 365 products.

**Live site:** https://katariyadharmesh.github.io/Portfolio/

## What is on the site

| Section | What you find there |
|---|---|
| About and Skills | Testing, automation and CI/CD, API, database and performance, process and tools |
| My Projects | One page per product I test (listed below) |
| Experience | Roles from Software Tester to Quality Assurance Team Lead |
| Education and Certifications | Degrees and ISTQB certification |
| Resume | PDF resume with a preview image |
| Contact | LinkedIn and email |

## Project pages

Each page explains the product in simple words, then shows my QA scope for it:
manual testing, test case management, bug lifecycle, communication with stakeholders,
test management and documentation.

| Folder | Product |
|---|---|
| `bsone-workplace` | bs one Workplace |
| `bsone-quality` | bs one Quality |
| `bsone-helpdesk` | bs one HelpDesk and Asset Management |
| `bsone-uplift` | bs one: uplift |
| `bsone-portal` | bs one: portal |
| `bsone-inbox` | bs one: Inbox (email-driven orders and invoices, with approval) |
| `bsone-companion` | bs one: companion (mobile app for SharePoint data) |
| `ediscovery-casepoint` | eDiscovery software (Casepoint) |

## Repository structure

```
Portfolio/
├── index.html          Home page
├── style.css           Shared styles for all pages
├── images/             Profile photos
├── resume/             Resume PDF and preview image
├── bsone-*/            One folder per bs one product, each with an index.html
├── ediscovery-casepoint/
└── README.md
```

## How it is built

- Plain static HTML and CSS. No framework, no build step, no dependencies.
- All pages share `style.css`, so the look stays the same everywhere.
- Hosted on GitHub Pages from the `main` branch (root folder). A push to `main` goes live in about 1 to 2 minutes.

## Run it locally

Open `index.html` in a browser. That is all.

## Adding a new project page

1. Create a folder (for example `bsone-newproduct`) with an `index.html`.
2. Copy the structure of an existing project page and link `../style.css`.
3. Add a project card for it in the "My Projects" section of the home page `index.html`.

## Note

The project pages describe products and my testing work only. They contain no customer names, customer data or confidential details.
