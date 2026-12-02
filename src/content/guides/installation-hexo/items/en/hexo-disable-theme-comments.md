Many Hexo themes include settings for third-party comment systems. If your theme already renders a comment section, disable it in the theme configuration so that posts do not show two comment sections.

The default theme, `landscape`, renders a comment section on posts when `disqus_shortname` is set, or when `valine.enable` is `true` and the Valine `appId` and `appKey` are set. To disable these, remove the `disqus_shortname` value and set `valine.enable` to `false` in the theme configuration (`_config.landscape.yml` in the site root, or the theme's own `_config.yml`).

For other themes, refer to the theme's documentation for the name of its comment settings.
