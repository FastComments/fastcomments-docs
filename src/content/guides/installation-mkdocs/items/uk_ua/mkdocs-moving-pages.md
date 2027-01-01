Гілку коментарів сторінки ідентифікує її [urlId](/guide-customizations-and-configuration.html#url-id), який шаблони з цього посібника генерують зі шляху сторінки. Зміна назви сторінки або домену сайту не впливає на її гілку.

Шлях змінюється, коли ви перейменовуєте або переміщуєте Markdown-файл, або коли змінюєте налаштування `use_directory_urls`. Тоді сторінка завантажує нову, порожню гілку. Існуючі коментарі зберігаються під попереднім шляхом.

Щоб зберегти гілку під час переміщення сторінки, встановіть `comments_id` у front matter переміщеної сторінки на її попередній шлях:

[inline-code-attrs-start title = 'Front Matter переміщеної сторінки'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Значення має точно збігатися з попереднім `urlId`, включно з початковим і кінцевим слешами. Для сторінки, згенерованої з `docs/guide/install.md`, значенням є `/guide/install/`. Якщо `use_directory_urls` має значення `false`, значенням є `/guide/install.html`.

`comments_id` — це властивість, визначена шаблонами з цього посібника, а не налаштування MkDocs. Дві сторінки з однаковим `comments_id` показують одну й ту саму гілку.