# ZedKa Automation — Portfolio

**Live demo:** https://issamzedka.github.io/issam-services/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Store owners need to see proof of work before trusting an automation specialist with their orders.

## Solution

Portfolio site presenting AI automation services for Shopify and e-commerce: WhatsApp orders, COD confirmation, invoices and fast customer replies, with live demos.

## Features

- Service presentation EN/FR/AR
- Live demo links
- Case-study style project cards
- Contact / WhatsApp call to action

## How it works

1. Visitor lands on portfolio
2. Explores services and live demos
3. Contacts ZedKa Automation

## Tech stack

HTML, CSS, JavaScript, GitHub Pages

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
