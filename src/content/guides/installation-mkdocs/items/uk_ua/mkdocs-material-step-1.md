У кореневій папці вашого проєкту (папка, що містить `mkdocs.yml`), створіть такі папки та порожні файли:

[inline-code-attrs-start title = 'Розташування файлів'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Додайте такі налаштування до `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Об'єднайте ці налаштування з тими, що вже є у файлі. Якщо `custom_dir` вже встановлено, використовуйте наявну папку замість `overrides`.

- `site_url` — це адреса, за якою опубліковано сайт. MkDocs використовує її для генерації повної URL-адреси кожної сторінки, яку FastComments використовує для посилань у листах сповіщень та на сторінці модерації. Миттєве завантаження (`navigation.instant`) також потребує цього налаштування.
- `custom_dir` — це папка, що містить перевизначення шаблонів. Файли в ній замінюють файли теми з таким самим шляхом.
- Шляхи `extra_javascript` є відносними до папки `docs`.