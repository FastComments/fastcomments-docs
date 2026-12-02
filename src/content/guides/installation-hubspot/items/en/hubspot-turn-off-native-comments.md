HubSpot blog comments are enabled or disabled per blog in the blog settings. Turn them off before adding FastComments so that posts do not show two comment forms.

1. In your HubSpot account, click the settings icon in the top navigation bar.
2. In the left sidebar, go to `Content` > `Blog`.
3. If the account has more than one blog, select the blog in the `Current view` dropdown menu.
4. Click the `Comments` tab.
5. Turn off the `Turn on commenting` switch.
6. Click `Save`.

Editing blog settings requires the Website settings permission in HubSpot.

HubSpot blog post templates output the native comments module inside an `{% if group.allow_comments %}` block, so the native comment form is no longer rendered once commenting is turned off for the blog.
