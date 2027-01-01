Document360 has an optional Content Security Policy (CSP) setting that limits which external resources the knowledge base site can load. If it is enabled, add the FastComments domains to the policy. If it is not enabled, no change is required.

1. In the Knowledge base portal, go to `Settings` > `Knowledge base site` > `Security`.
2. Add `https://cdn.fastcomments.com` to the `Script source` field.
3. Add `https://fastcomments.com` to the `Frame source` field.
4. Click `Save`.

Separate multiple domains in a field with commas.

For FastComments accounts in the EU region, use `https://cdn-eu.fastcomments.com` and `https://eu.fastcomments.com` instead.

If the widget does not appear, open the browser developer console on an article page and check for messages that mention `Content-Security-Policy`.
