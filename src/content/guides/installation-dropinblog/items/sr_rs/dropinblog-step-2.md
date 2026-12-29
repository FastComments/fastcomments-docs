Отвара се уређивач исечка. Изнад области садржаја изаберите `Code View`, а затим налепите следећи код у област садржаја:

[inline-code-attrs-start title = 'DropInBlog FastComments Smart Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Када сте пријављени на FastComments, исечак садржи ваш ID станара (tenant ID) уместо `demo`. Ако и даље приказује `tenantId: 'demo'`, пријавите се и поново учитајте ову страницу, или замените `demo` вашим ID-ом станара.

У пољу `Snippet Name` десно, унесите назив као што је `FastComments`. Назив се приказује само унутар DropInBlog-а. Оставите `Active` укључено.

<div class="screenshot white-bg">
    <div class="title">FastComments код у уређивачу исечка</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="FastComments код налепљен у Code View уређивача DropInBlog Smart Snippet-а" />
</div>

Када се исечак сачува, уређивач преформатише код и додаје `<br>` унутар `<div>`. Ово не утиче на одељак за коментаре.