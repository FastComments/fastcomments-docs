This guide adds the FastComments live commenting widget to a site whose content is managed in Strapi. Strapi is a headless CMS and does not render pages, so the widget is added to the frontend application that renders Strapi entries. Each comment thread is identified by the entry's `documentId`, so the thread stays attached to the entry when its slug or URL changes.

Strapi does not include a comment system for site visitors. The Strapi Marketplace lists third-party plugins for this, such as Comments (`strapi-plugin-comments`, maintained by Sensinum), which stores comments as content types in the Strapi database. FastComments stores comments on FastComments servers and does not require a Strapi plugin.

This tutorial requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
