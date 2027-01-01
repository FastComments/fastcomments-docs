The comment thread is identified by the Wagtail page ID, so the thread follows the page record.

- Moving a page, or changing its slug, keeps its ID. The page keeps its comments.
- Copying a page creates a new page with a new ID. The copy starts with an empty thread, and the original page keeps its comments.
- An alias of a page is a separate page with its own ID. It has its own thread.

#### Translated Pages

In Wagtail, each translation of a page is a separate page with its own ID. By default, each translation therefore has its own comment thread.

Translations of the same page share the same `translation_key` value, a UUID. Wagtail's `simple_translation` module keeps this value when it copies a page to another language. To show one comment thread on all translations of a page, use the translation key as the `urlId` in `includes/fastcomments.html`:

[inline-code-attrs-start title = 'One Thread for All Translations'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail gives a page a new `translation_key` when the page is copied in the page explorer, so a copy still has its own thread.

Choose the value before the site has comments. Changing `urlId` on a live site makes each page load a different thread, and comments in the existing threads are no longer shown.
