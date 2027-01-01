This guide adds the FastComments live commenting widget to the articles of a Document360 knowledge base site, using the site's custom JavaScript setting.

A Document360 knowledge base site is a single page application. When a reader opens another article, only the article content is replaced, and the page does not reload. The code in this guide runs on Document360's `articleload` event, so each article shows its own comment thread.

Adding custom JavaScript requires a user account with admin-level access to the Knowledge base portal.

Document360 has built-in integrations for the Disqus and Commento comment systems. If one of them is enabled, turn it off as described in [Step 1](#document360-turn-off-existing-comments).

This guide requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
