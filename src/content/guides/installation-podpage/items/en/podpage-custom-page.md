1. In the Podpage dashboard, go to `Pages` and open the custom page that should have comments. To create a new page, go to `Pages` > `Add Custom Page` and enter a `Page Title`.
2. In the page content editor, click the `<>` button to switch to the HTML source view.
3. Paste the following code where the comments should appear, for example after the last paragraph of the page:

[code-example-start config = {}; title = 'FastComments Podpage Code'; code-example-end]

4. Click `Save`.
5. View the page on your website to confirm that the comment widget appears.

If you are logged in to FastComments, the snippet above contains your tenant ID. If the tenant ID in the snippet is `demo`, log in and reload this page, or replace `demo` with your tenant ID.

If `Draft Mode` is on in the page editor, changes to an existing page are saved to a draft. Click `Publish` to make them visible to visitors.

The snippet contains both the element the widget renders into and the script that loads it. Nothing needs to be added to the page's `Custom Javascript Code` field, or to the site-wide `Custom Code` panel in `Design` > `Advanced Design`.
