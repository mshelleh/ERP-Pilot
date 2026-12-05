# Small Business ERP Pilot

A proof-of-concept for a flexible ERP system that helps small businesses bring
their day-to-day operations into one place. The pilot is intended to start with
a familiar, generic workflow and then be shaped around each business's actual
processes.

## Run the pilot

Open `index.html` in a modern web browser. It is a self-contained HTML, CSS,
and JavaScript demo; no install or server is required. The sample data is
fictional and changes made during a session reset when the page is refreshed.

The interface uses a charcoal, warm-white, and orange palette. All sample
business names, customer records, products, orders, and figures are fictional.

This first version is a frontend prototype, not a production ERP. It has no
database, user accounts, or Python backend. A future Python service can provide
business logic, APIs, and persistent data while this web interface remains the
browser-based frontend.

## POC concept

Demonstrate a simple order-to-payment workflow:

1. Review a dashboard with example sales, open orders, and inventory levels.
2. Look up a customer and prepare a quote or sales order.
3. Check product availability and record the order.
4. Track fulfillment and create an invoice.
5. Review a basic report showing orders, revenue, and low-stock items.

This gives a business a concrete way to react to the idea without assuming
every business works the same way. The screens, terminology, workflow, and
priority modules can be adapted after learning how that business operates.

## Possible areas to tailor

- Sales, quotes, and customer management
- Purchasing, suppliers, and inventory
- Invoicing and financial reporting
- Scheduling, jobs, or service operations
- User roles, approvals, and business-specific reports

These are discussion areas for the POC, not a claim that the features are
already implemented.

## Discovery conversation

Use the demo to ask:

- What systems or spreadsheets do you use today?
- Where do you enter the same information more than once?
- Which handoffs or approvals slow work down?
- What information do you need to see each day?
- Which one workflow would be most valuable to improve first?

The answers can guide a focused next iteration rather than trying to build a
one-size-fits-all ERP up front.
