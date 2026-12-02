У HTML теме пронађите затварајућу ознаку `{/block:Posts}`. Tumblr приказује све између `{block:Posts}` и `{/block:Posts}` једном за сваки пост. Налепите следећи код директно пре `{/block:Posts}`:

[inline-code-attrs-start title = 'Tumblr FastComments код'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Када сте пријављени на FastComments, исечак садржи ваш ID станара (tenant ID) уместо `demo`. Ако и даље приказује `tenantId: 'demo'`, пријавите се и поново учитајте ову страницу, или замените `demo` вашим ID-ом станара.

Да бисте проверили резултат, кликните на `Update Preview`. Када завршите, кликните на стрелицу за назад, а затим на `Save`.

Код функционише на следећи начин:

- `{block:PermalinkPage}` приказује свој садржај само на страницама пермалинкова постова, тако да виџет није додат на странице које приказују више постова.
- `{PostID}` је нумерички ID поста и користи се као `urlId`. Нит коментара остаје везана за пост ако се његов пермалинк промени.
- `{JSPermalink}` исписује пермалинк поста као JavaScript стринг, укључујући наводнике. Чува се као веза ка посту у обавештењима и алатима за модерацију.

Да бисте позиционирали виџет на другом месту на страници пермалинка, преместите код на другу локацију унутар блока `{block:Posts}`.