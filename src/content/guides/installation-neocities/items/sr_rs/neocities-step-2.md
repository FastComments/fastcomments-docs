Налепите следећи код у датотеку на позицији где треба да се налази одељак за коментаре, на пример непосредно пре затварајуће ознаке `</body>`:

[inline-code-attrs-start title = 'FastComments код за Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Када сте пријављени на FastComments, исечак садржи ваш ID станара (tenant ID) уместо `demo`. Ако и даље приказује `tenantId: 'demo'`, пријавите се и поново учитајте ову страницу, или замените `demo` вашим ID-ом станара.

`<div>` је контејнер у који се виџет приказује. Да бисте поставили одељак за коментаре на друго место на страници, преместите `<div>` и задржите две `<script>` ознаке после њега.