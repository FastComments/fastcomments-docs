Шаблон из корака 2 приказује виџет на страницама где је својство `comments` `true`.

#### Једна страница

Додајте `comments: true` у front matter на врху Markdown фајла странице:

[inline-code-attrs-start title = 'Front matter странице'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Све странице у фолдеру

Meta додатак примењује front matter на сваку страницу у фолдеру и његовим подфолдерима. Укључен је у Material for MkDocs 9.6.0 и новијим верзијама. Омогућите га у `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs омогућава `search` додатак подразумевано само када подешавање `plugins` није присутно, тако да наведите `search` експлицитно да бисте задржали траку за претрагу.

Креирајте фајл са именом `.meta.yml` у фолдеру, на пример `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Да бисте искључили коментаре за једну страницу у фолдеру, поставите `comments: false` у front matter те странице.

#### Све странице

Да бисте приказали коментаре на свакој страници без meta додатка, замените прву линију у `overrides/partials/comments.html` следећим:

[inline-code-attrs-start title = 'Услов за све странице'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Странице које поставе `comments: false` у свом front matter не приказују виџет. Странице са листом постова које генерише blog додатак користе шаблон који не укључује comments partial, тако да се виџет појављује на блог постовима, а не на листама.

#### Преглед сајта

Покрените локални сервер са `mkdocs serve` и отворите страницу која има омогућене коментаре. Виџет се појављује испод садржаја странице.

Локални преглед и објављени сајт користе исти `urlId` за страницу, тако да се коментари објављени у прегледу додају у нит објављене странице.