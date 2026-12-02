Hexo учитава сваки JavaScript фајл у фасцикли `scripts` сајта током иницијализације.

У кореном фолдеру вашег Hexo сајта (фолдеру који садржи `_config.yml`), направите фасциклу под називом `scripts` ако не постоји. Унутар ње, направите фајл под називом `fastcomments.js`:

[inline-code-attrs-start title = 'Локација фајла'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Користите фасциклу `scripts` сајта, а не фасциклу унутар теме, како би фајл био сачуван када се тема ажурира или замени.