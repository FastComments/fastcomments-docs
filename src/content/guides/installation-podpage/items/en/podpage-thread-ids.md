Each page has its own comment thread. By default, the widget identifies the thread by the page URL, so the same code can be pasted into more than one custom page.

Changing the page's slug, or connecting a custom domain to the site, changes the page URL. The page then shows a new, empty thread. To keep the same thread when the URL changes, set `urlId` to a fixed value:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'FastComments Podpage Code With a Fixed Thread ID'; code-example-end]

Use a different `urlId` value on each page. Pages with the same value show the same comments. Set the value before the page receives comments, because comments left under the page URL do not appear under a new `urlId`.

See the [urlId documentation](/guide-customizations-and-configuration.html#url-id) for more information.
