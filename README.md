# Pie Shop Storefront

A small storefront built in 2021 with HTML, CSS, and vanilla JavaScript. It has a home page, catalog, contact page, and order form. The catalog and checkout carry a selected product between pages without a front-end framework.

## How an order moves through the site

1. The customer chooses a pie on the catalog page. JavaScript reads its display details and stores a JSON record in the browser's `localStorage` under `order`.
2. The order page reads the record, fills in the product preview, and copies the JSON into a hidden form field.
3. The page requests browser geolocation. If the visitor declines, the coordinates remain empty in the serialized location object.
4. The form posts to a development endpoint at `http://localhost:7071/api/post`. This repository contains the front end. A working form submission needs a separate service at that endpoint.

| Entry point | Purpose |
| --- | --- |
| [index.html](index.html) | Storefront home |
| [pies.html](pies.html) | Product catalog and selection |
| [order.html](order.html) and [index.js](index.js) | Order form, saved selection, location lookup, and handoff |
| [contact.html](contact.html) and [site.css](site.css) | Contact page and shared styles |

## Implementation and checks

The pages use HTML forms and links, CSS for the shared layout, the DOM API for rendering, and browser Web Storage and Geolocation APIs. The runnable workflow ends at the HTTP request to the local API. The repository records no conversion, latency, or accessibility measurements.

## Run locally

From the repository root, start a static server.

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`, choose a pie, and check that the order page shows the selection. Try the page with location access allowed and denied. Use test values when exploring the form. A deployed checkout would also need server-side validation and authoritative pricing because shoppers can edit browser storage and hidden fields.
