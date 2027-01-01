Generate the site and start the local server from the root folder of the project:

[inline-code-attrs-start title = 'Preview the Site'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Open an article at `http://localhost:8000/`. The widget appears below the article.

The `--autoreload` option watches the content, the settings file, and the theme. It does not watch the folders in `THEME_TEMPLATES_OVERRIDES`, so restart the command after editing `theme_overrides/article.html`.

#### SITEURL in Development and Production

A project created with `pelican-quickstart` has two settings files:

- `pelicanconf.py` is used for local development and sets `SITEURL = ""`. The template then leaves out `url`, and the widget uses the address of the page in the browser.
- `publishconf.py` is used for the published site. Set `SITEURL` in this file to the address of the site, including `https://` and without a trailing slash.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` imports the settings from `pelicanconf.py`, so `THEME_TEMPLATES_OVERRIDES` does not need to be repeated.

Generate the production version of the site with `publishconf.py`, then deploy the `output` folder with your usual workflow:

[inline-code-attrs-start title = 'Generate the Production Site'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

The `urlId` of an article is the same in both versions, so comments posted in the local preview are added to the thread of the published article.
