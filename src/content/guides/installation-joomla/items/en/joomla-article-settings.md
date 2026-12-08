The plugin adds a **FastComments** tab to the article editor in the administrator and on the front end.

<div class="screenshot white-bg">
    <div class="title">FastComments Tab in the Article Editor</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="FastComments Tab in the Article Editor" />
</div>

| Setting | Description |
|---|---|
| **Comments** | **Use plugin settings** applies the plugin's category rules. **Show** and **Hide** override them for this article. |
| **Thread Identifier** | Empty uses `joomla-article-<id>`. Set a value to use a different thread. |

A custom Thread Identifier has two uses:

- **Keeping an imported thread.** If comments were imported from another system under a different identifier, such as the article's old URL, enter that identifier to show the imported comments on the article.
- **Sharing a thread between articles.** Articles with the same identifier show the same comments. When one of them is deleted, page sync leaves the shared thread in place.
