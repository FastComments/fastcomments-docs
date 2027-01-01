Softr Classic apps have a single-page application (SPA) mode under `Settings`, `Advanced`. It is off by default. When it is on, the app moves between pages without reloading the whole page.

In SPA mode, code in the app-level header and footer runs only once, on the first page load. Keep the FastComments code in the Custom Code block of each page, and do not move it to the app-level custom code settings.

The FastComments script removes the widget when its element is removed from the page, so the snippets in this guide do not need cleanup code.
