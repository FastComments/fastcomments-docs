In the root folder of your project (the folder that contains `mkdocs.yml`), create the following folders and empty files:

[inline-code-attrs-start title = 'File Locations'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Add the following settings to `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Merge these settings with the ones already in the file. If `custom_dir` is already set, use the existing folder instead of `overrides`.

- `site_url` is the address the site is published at. MkDocs uses it to generate the full URL of each page, which FastComments uses for links in notification emails and on the moderation page. Instant loading (`navigation.instant`) also requires it.
- `custom_dir` is the folder that contains template overrides. Files in it replace theme files with the same path.
- `extra_javascript` paths are relative to the `docs` folder.
