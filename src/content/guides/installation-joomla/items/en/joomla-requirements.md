- Joomla 4.4 or later, including Joomla 5 and 6
- PHP 7.4 or later on Joomla 4.4, and PHP 8.1 or later on Joomla 5 and 6, as Joomla itself requires
- A [FastComments](https://fastcomments.com) account. Secure SSO, page sync and author emails also need your API Secret.

For Joomla 3.9 and 3.10, use the [Joomla 3 package](#joomla-3-and-k2) instead.

The extension depends only on Joomla core. Scripts load through Joomla's Web Asset Manager with no inline scripts, so the widget works under a strict Content Security Policy.

A `<noscript>` fallback shows server-rendered comments to visitors and crawlers without JavaScript.
