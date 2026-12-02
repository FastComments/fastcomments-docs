This guide adds the FastComments live commenting widget to a site whose content is managed in Sanity. Sanity stores content and serves it through its APIs but does not render the public site, so the widget is added to the frontend application that renders Sanity documents. Each comment thread is identified by the document's `_id`, so the thread stays attached to the document when its slug or URL changes.

Sanity does not provide comments for site visitors. Sanity Studio includes a Comments feature, available on the Growth plan, which lets Studio users comment on fields and text while editing content. These comments are for content teams and are not displayed on the public site.

This tutorial requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
