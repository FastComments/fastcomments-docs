Исти код се може налепити непромењен на сваку страницу којој су потребни коментари. Свака страница добија сопствену нит коментара, идентификовану адресом странице.

Neocities сервира HTML фајл без `.html` екстензије и преусмерава `/about.html` на `/about`. Страница стога има једну адресу и једну нит.

Neocities нема шаблоне страница, тако да се код додаје сваком HTML фајлу посебно. Сајт направљен генератором статичких сајтова и отпремљен на Neocities може поставити код само једном у layout фајл генератора.

## Задржавање нити при преименовању фајла

Преименовање или померање фајла мења адресу странице. Страница тада приказује нову, празну нит, а постојећи коментари остају везани за стару адресу.

Да би коментари остали везани за страницу без обзира на име фајла, поставите фиксни `urlId`:

[inline-code-attrs-start title = 'Neocities FastComments код са фиксним urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Користите различит `urlId` на свакој страници. Странице које користе исти `urlId` приказују исту нит. Погледајте [Како су коментари везани за странице и чланке](/guide-customizations-and-configuration.html#url-id) за детаље.