Scripts are loaded when Hexo starts. If `hexo server` is already running, stop it and start it again so that it loads `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Start the Local Server'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Open a post at `http://localhost:4000/` to check that the comment widget appears below the post content.

When the widget appears as expected, generate and deploy the site with your usual workflow, for example:

[inline-code-attrs-start title = 'Generate and Deploy'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` removes the cache file and the previously generated files, so all posts are regenerated with the new script.
