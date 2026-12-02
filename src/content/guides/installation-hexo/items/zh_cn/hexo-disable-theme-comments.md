许多 Hexo 主题包含第三方评论系统的设置。如果你的主题已经渲染了评论区，请在主题配置中将其禁用，以免文章显示两个评论区。

默认主题 `landscape` 在设置了 `disqus_shortname`，或者 `valine.enable` 为 `true` 且设置了 Valine 的 `appId` 和 `appKey` 时，会在文章上渲染评论区。要禁用这些功能，请在主题配置（站点根目录下的 `_config.landscape.yml`，或主题自身的 `_config.yml`）中移除 `disqus_shortname` 的值，并将 `valine.enable` 设置为 `false`。

对于其他主题，请参阅主题文档以了解其评论设置的名称。