Predloga za komentarje izpiše drugačen `urlId` za vsako stran. Če je vključena znotraj predpomnjene predloge (cached fragment), mora ključ predpomnilnika identificirati stran. Sicer se fragment, predpomnjen za eno stran, izpiše tudi na drugih straneh, te strani pa prikažejo komentarje prve strani.

Wagtailova oznaka `{% wagtailpagecache %}` vključuje stran in spletno mesto v ključ predpomnilnika:

[inline-code-attrs-start title = 'Predpomnjen fragment s komentarji'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Pri `{% wagtailcache %}` podajte ID strani kot dodatni argument, na primer `{% wagtailcache 500 comments page.pk %}`.

Obe Wagtailovi oznaki preskočita predpomnilnik v predogledih. Djangojeva lastna oznaka `{% cache %}` tega ne stori, zato lahko predogled shrani fragment brez pripomočka (widget), ki se nato izpiše na objavljeni strani. Uporabite eno od Wagtailovih oznak za fragmente, ki vsebujejo predlogo za komentarje, ali pa postavite vrstico `{% include %}` izven predpomnjenega fragmenta.

Komentarje brskalnik naloži iz FastComments, zato predpomnjene strani in fragmenti prikazujejo nove komentarje brez brisanja predpomnilnika.