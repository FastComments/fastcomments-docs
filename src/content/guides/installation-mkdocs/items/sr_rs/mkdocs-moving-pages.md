Нит коментара странице идентификује се преко њеног [urlId](/guide-customizations-and-configuration.html#url-id), који шаблони у овом водичу генеришу из путање странице. Промена наслова странице или домена сајта не утиче на њену нит.

Путања се мења када преименујете или преместите Markdown фајл, или када промените подешавање `use_directory_urls`. Страница тада учитава нову, празну нит. Постојећи коментари остају сачувани под претходном путањом.

Да бисте задржали нит при премештању странице, поставите `comments_id` у front matter дела премештене странице на њену претходну путању:

[inline-code-attrs-start title = 'Front Matter дела премештене странице'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Вредност мора тачно одговарати претходном `urlId`, укључујући почетну и завршну косу црту. За страницу генерисану из `docs/guide/install.md`, вредност је `/guide/install/`. Ако је `use_directory_urls` постављено на `false`, вредност је `/guide/install.html`.

`comments_id` је својство које дефинишу шаблони у овом водичу и није MkDocs подешавање. Две странице са истим `comments_id` приказују исту нит.