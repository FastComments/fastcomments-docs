The FastComments Joomla extension adds real-time comments, live chat, collab chat and image chat to Joomla articles. It works with Joomla 4.4, 5 and 6. For Joomla 3 sites, including comments on K2 items, see [Joomla 3 and K2](#joomla-3-and-k2).

The extension is a single package that installs:

- **Content - FastComments**, a plugin that adds the comment widget to articles and comment counts to article lists
- **FastComments - Widget**, a module that places comments, live chat, collab chat or image chat on any page
- **FastComments - Recent Comments**, **Recent Discussions** and **Top Pages** modules
- a shared library the plugin and modules use

<div class="screenshot white-bg">
    <div class="title">Comments Below a Joomla Article</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Comments Below a Joomla Article" />
</div>

## Install the package

1. Download `pkg_fastcomments-<version>.zip` from the [latest release](https://github.com/FastComments/fastcomments-joomla/releases/latest). Use the package ZIP, not the "Source code" archives, which are not installable.
2. In the Joomla administrator, go to `System > Install > Extensions`.
3. On the `Upload Package File` tab, drop in the ZIP.

The installer checks the Joomla and PHP versions, installs all parts of the package, and enables the plugin. The confirmation message links to the plugin settings.

## Updates

The package registers the FastComments update server. New versions appear under `System > Update > Extensions` and install like any other Joomla update. Settings are kept across updates.

<sup>Note!</sup> The extension depends only on Joomla core. There are no other extensions or libraries to install.
