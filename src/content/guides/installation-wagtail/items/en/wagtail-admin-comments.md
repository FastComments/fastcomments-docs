Wagtail includes a comments feature in the page editor. Editors use it to leave notes on a page's fields and reply to each other in the admin. These comments are not shown to visitors of the site, and they are not related to FastComments. Both can be used on the same site.

Admin comments are enabled by default. They are controlled by a Django setting:

[inline-code-attrs-start title = 'Turn Off Wagtail Admin Comments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

This setting has no effect on the FastComments widget. FastComments comments are moderated in your [FastComments account](https://fastcomments.com/auth/my-account), not in the Wagtail admin.
