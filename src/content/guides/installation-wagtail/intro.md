This guide adds the FastComments live commenting widget to a Wagtail site. The widget code is placed in a Django template that page templates include, so each Wagtail page gets its own comment thread.

The comments feature included with Wagtail is for editors working in the admin and does not add comments to the public site. See [Wagtail Admin Comments](#wagtail-admin-comments).

Installation requires access to the project's templates. The optional per-page setting also requires a change to the page model and a database migration.

This guide requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
