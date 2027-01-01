This guide adds the FastComments live commenting widget to the articles of a site built with Pelican.

Pelican generates static pages and does not store comments. Its default theme, `notmyidea`, has built-in support for Disqus. If your site uses it, see [Remove Disqus Comments](#pelican-remove-disqus).

The method in this guide uses Pelican's `THEME_TEMPLATES_OVERRIDES` setting to extend the theme's article template from a folder in your project. The installed theme is not edited, so the change is kept when the theme is updated.

This guide requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
