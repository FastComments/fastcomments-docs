The code sets `urlId`, which identifies the comment thread, to the path of the article. For example, the article at `https://docs.example.com/docs/set-up-billing` has the `urlId` `/docs/set-up-billing`. Query parameters, the URL hash, and the domain are not part of the value.

- Changing an article's slug changes its path, and the article then shows a new, empty thread. A redirect rule in Document360 does not move the comments. Changing only the title does not change the slug.
- An article in the default language can be available both with and without the language code in its URL, such as `/docs/en/set-up-billing` and `/docs/set-up-billing`. The code removes the default language code from the path so that both URLs show the same thread.
- Translations in other languages keep their language code in the path, so each translation has its own thread.

Changing `DEFAULT_LANGUAGE` after comments have been left changes the `urlId` of some articles, which then show a different thread.

See the [urlId documentation](/guide-customizations-and-configuration.html#url-id) for more information.
