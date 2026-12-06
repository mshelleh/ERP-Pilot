# Noor Ala Noor ERP Pilot

A customer-specific ERP concept for Noor Ala Noor, shaped around the lighting,
building automation, integrated-systems, project coordination, and post-install
support areas described on the company's public website. It is a discussion
prototype, not an official Noor Ala Noor system.

## Run the pilot

Open `index.html` in a modern web browser. It is a self-contained HTML, CSS,
and JavaScript demo; no install or server is required. Example clients,
projects, products, prices, orders, stock, and campaign figures are fictional
placeholders. Changes made during a session reset when the page is refreshed.
Saving a valid sales order also creates an Active campaign record in the
Marketing view, linked to the order and client. This prototype does not send
email, ads, or other external messages.

The interface uses a charcoal, warm-white, and muted gold palette. The
company-specific workflow is a draft and should be validated with Noor Ala
Noor before using real customer, supplier, project, or financial data.

This first version is a frontend prototype, not a production ERP. It has no
database, user accounts, or Python backend. A future Python service can provide
business logic, APIs, and persistent data while this web interface remains the
browser-based frontend.

## POC concept

Demonstrate an operations workspace for a project-based lighting and
integrated-systems business:

1. Review a dashboard of illustrative project, order, and stock indicators.
2. Track example projects through design, client review, installation, and
   support.
3. Review a sample lighting and integrated-systems catalog and stock levels.
4. Manage fictional client accounts, sales orders, and marketing campaigns.
5. Review basic operational reports.

This gives a business a concrete way to react to the idea without assuming
every business works the same way. The screens, terminology, workflow, and
priority modules can be adapted after learning how that business operates.

## Possible areas to tailor

- Project phases, design reviews, client approvals, and handoffs
- Product catalog, supplier data, pricing, and stock locations
- Site scheduling, installation, commissioning, and support visits
- Quote-to-order, invoicing, and project profitability
- Client handover, maintenance history, and operational reporting

These are discussion areas for the POC, not a claim that the features are
already implemented or connected to Noor Ala Noor's systems.

## Discovery conversation

Use the demo to ask:

- Which project phases and approvals should the workspace reflect?
- How do design, product selection, installation, and support hand off today?
- Which product, supplier, and stock details are needed to prepare quotes?
- What should teams see before a site visit or client handover?
- Which workflow would be most valuable to pilot first?

The answers can guide a focused next iteration rather than trying to build a
one-size-fits-all ERP up front.

## Process map

See the [sales order to Marketing campaign process map](docs/process-maps/sales-order-to-marketing-process.svg)
for the linked order and campaign flow. It ends when the campaign becomes
active in the Marketing section; it does not represent an external message send.
