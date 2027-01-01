В основната папка на вашия проект (папката, която съдържа `mkdocs.yml`), създайте следните папки и празни файлове:

[inline-code-attrs-start title = 'Местоположения на файловете'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Добавете следните настройки към `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Обединете тези настройки с вече съществуващите във файла. Ако `custom_dir` вече е зададен, използвайте съществуващата папка вместо `overrides`.

- `site_url` е адресът, на който сайтът е публикуван. MkDocs го използва за генериране на пълния URL на всяка страница, който FastComments използва за връзки в имейлите с известия и на страницата за модериране. Мигновеното зареждане (`navigation.instant`) също го изисква.
- `custom_dir` е папката, която съдържа заместващите шаблони. Файловете в нея заместват файловете на темата със същия път.
- Пътищата в `extra_javascript` са относителни спрямо папката `docs`.