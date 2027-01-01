В корневой папке вашего проекта (папке, содержащей `mkdocs.yml`), создайте следующие папки и пустые файлы:

[inline-code-attrs-start title = 'Расположение файлов'; type = 'text'; isFunctional = false; inline-code-attrs-end]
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

Добавьте следующие настройки в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Объедините эти настройки с уже имеющимися в файле. Если `custom_dir` уже задан, используйте существующую папку вместо `overrides`.

- `site_url` — это адрес, по которому опубликован сайт. MkDocs использует его для генерации полного URL каждой страницы, а FastComments — для ссылок в письмах с уведомлениями и на странице модерации. Мгновенная загрузка (`navigation.instant`) также требует этого параметра.
- `custom_dir` — это папка, содержащая переопределения шаблонов. Файлы в ней заменяют файлы темы с тем же путём.
- Пути в `extra_javascript` указываются относительно папки `docs`.