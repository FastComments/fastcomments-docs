These steps apply to Softr Classic apps.

1. Open the app in Softr Studio and go to the page that should have comments.
2. Add a block, and select `Static`, then `Custom code`.
3. Open the block settings and paste the following code:

[code-example-start config = {}; title = 'FastComments Softr Code'; code-example-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. If the tenant ID in the snippet is `demo`, log in and reload this page, or replace `demo` with your tenant ID.

Click `Preview` to check the page, then publish the app.

The widget identifies the comment thread by the page URL, so the same code can be added to several static pages and each page has its own thread. For a page that contains an Item Details block, use the [item details](#softr-item-details) code instead.
