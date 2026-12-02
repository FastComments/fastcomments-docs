Paste the following code into the embed code box, then click **Next** and **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments Code'; code-example-end]

Change the two highlighted values for each page:

- `urlId` identifies the comment thread. Use a different value on each page, for example `'about-page'` or `'contact-page'`. Pages that use the same `urlId` show the same thread.
- `url` is the published address of the page. It is used for links to the page, for example in notification emails.

Google Sites runs embed code in a separate frame served from a Google domain, not on the page address of your site. Without `urlId`, the widget uses the address of that frame, which changes between page loads, so the thread would not be found again. Set `urlId` in every embed.
