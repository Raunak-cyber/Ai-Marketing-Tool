# Meridian — Marketing OS

A high-fidelity front-end prototype for a multi-business AI marketing department. It demonstrates the core operating model: isolated business workspaces, agent-led intelligence, strategy, website audits, content planning, CRM, workflow design and executive reporting.

## Run locally

No package installation is needed. Open `index.html` in a browser, or serve the folder with any static file server.

## What is implemented

- Three independent demo businesses in different industries: healthcare, fine jewellery and hospitality.
- Isolated workspace switching, including industry-specific metrics, priorities, audit findings, strategy and CRM opportunities.
- An add-business onboarding flow that saves a new, isolated workspace in browser local storage.
- Responsive dashboard and dedicated Intelligence, Strategy, Website & CRO, Content Studio, CRM, Automations and Reports views.
- Explicit review/approval cues for campaign, publishing, website and automation actions.

## Product boundary

This first pass is a browser-only product prototype. The live integrations described in the product brief (tenant-authenticated database, real web crawling, CRM/social connections, n8n execution, analytics ingestion and permissioned publishing) should be added through a backend before using it with customer data or live channels.

## Files

- `index.html` — application structure
- `styles.css` — responsive visual system
- `app.js` — workspace data, views and interactions
