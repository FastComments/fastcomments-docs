Шаблон блог поста са кодом (фајл шаблона означен са `templateType: blog_post`) може да прикаже виџет помоћу HubL-а. Овај метод поставља `urlId` на ID поста, који остаје исти када се промени URL слаг поста.

Креирање и уређивање шаблона у дизајн менаџеру захтева дозволу Design tools у HubSpot-у.

1. У свом HubSpot налогу, идите на `Content` > `Design Manager`. Ако ваш налог приказује мени `More`, идите на `More` > `Content` > `Design Manager`.
2. У претраживачу кликните на шаблон блог поста који користи ваш блог. Шаблон се приказује у уређивачу кода.
3. Пронађите блок који приказује HubSpot модул за коментаре. У HubSpot-овој boilerplate теми изгледа овако:

[inline-code-attrs-start title = 'HubSpot модул за коментаре у шаблону блог поста'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Замените тај блок доњим исечком. Ако шаблон нема блок за коментаре, додајте исечак после елемента који приказује `content.post_body`.

[inline-code-attrs-start title = 'Исечак за HubSpot шаблон блог поста'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Користите падајући мени `Preview` да проверите шаблон, а затим кликните `Publish changes`.

Замените `demo` са вашим ID-јем закупца (tenant ID), који је приказан у [исечку кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Исечак користи следеће HubL променљиве:

- `content.id`: јединствени ID блог поста. Користи се као [urlId](/guide-customizations-and-configuration.html#url-id), тако да сваки пост има своју тему.
- `content.absolute_url`: пуна URL адреса поста. FastComments је користи за повезивање на пост из и-мејлова са обавештењима и странице за модерацију.
- `content.name`: наслов поста, који се чува са темом за употребу у алатима за модерацију.

Филтер `escape_js` ескапује вредности тако да наводници у наслову или URL-у не покваре JavaScript стринг.

Ако шаблон блог поста припада теми која се не може директно уређивати, као што је тема инсталирана са HubSpot маркетплејса, HubSpot-ова [документација за child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) описује како да креирате child theme и прегазите шаблоне родитељске теме. Број child themes које налог може да има зависи од HubSpot претплате.