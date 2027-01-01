The `notmyidea` theme shows a Disqus comment section on articles when both `DISQUS_SITENAME` and `SITEURL` are set. Because `SITEURL` is usually empty during development, the Disqus section may be absent from the local preview and present on the published site.

To show only FastComments, remove the `DISQUS_SITENAME` line from both `pelicanconf.py` and `publishconf.py`, then generate the site again. This also removes the theme's Disqus comment count script and the comment links on article listings.

The `simple` theme does not include a comment section.

Other themes can have their own comment settings. Refer to the theme's documentation for their names, and disable them so that articles do not show two comment sections.
