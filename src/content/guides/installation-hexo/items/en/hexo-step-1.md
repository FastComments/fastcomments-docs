Hexo loads every JavaScript file in the `scripts` folder of the site during initialization.

In the root folder of your Hexo site (the folder that contains `_config.yml`), create a folder named `scripts` if it does not exist. Inside it, create a file named `fastcomments.js`:

[inline-code-attrs-start title = 'File Location'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Use the `scripts` folder of the site, not a folder inside the theme, so that the file is kept when the theme is updated or replaced.
