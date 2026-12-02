Картица `Templates` у подешавањима блога садржи одељке `Header HTML` и `Footer HTML`. HubSpot приказује Footer HTML преко HubL променљиве `standard_footer_includes`, коју шаблони страница и блога морају да поставе пре затварајућег `</body>` тега. Код додат тамо извршава се на сваком посту без уређивања шаблона блог поста.

1. У свом HubSpot налогу кликните на икону подешавања у горњој навигационој траци.
2. У левој бочној траци идите на `Content` > `Blog`.
3. Ако налог има више од једног блога, изаберите блог у падајућем менију `Current view`.
4. Кликните на картицу `Templates`.
5. Изаберите `Use custom header/footer HTML for blog posts`. Без ове опције, Footer HTML важи и за страницу са списком блогова, која би тада приказивала сопствену нит коментара.
6. Налепите доњи исечак у footer HTML за блог постове.
7. Кликните на `Save` у доњем левом углу.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML исечак'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Виџет се убацује након првог елемента који одговара овом селектору.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Замените `demo` својим ID-ом станара (tenant ID), који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Скрипта поставља виџет након првог `<article>` елемента на страници. Ако ваш шаблон блог поста не умотава пост у `<article>` елемент, поставите `afterSelector` на CSS селектор који одговара елементу иза кога треба да буду коментари, нпр. контејнер тела поста. Ако ниједан елемент не одговара, виџет се додаје на крај `<main>` елемента, односно на крај странице ако не постоји `<main>` елемент.

Ако елемент са ID-ом `fastcomments-widget` већ постоји на страници, скрипта приказује виџет у том елементу.

`urlId` је постављен на путању странице, тако да сваки пост има своју нит коментара, а параметри упита или други домен не стварају одвојену нит. Промена URL слага поста мења његову путању, што покреће нову, празну нит за тај пост. Метод са [кодираним шаблоном блог поста](#hubspot-blog-post-template) идентификује нити по ID-у поста уместо тога.