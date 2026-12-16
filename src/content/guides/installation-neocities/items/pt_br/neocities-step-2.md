Cole o seguinte código no arquivo na posição onde a seção de comentários deve ficar, por exemplo, diretamente antes da tag de fechamento `</body>`:

[inline-code-attrs-start title = 'Código FastComments para Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Quando você estiver logado no FastComments, o snippet conterá o seu tenant ID no lugar de `demo`. Se ele ainda mostrar `tenantId: 'demo'`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

A `<div>` é o contêiner onde o widget é renderizado. Para colocar a seção de comentários em outro lugar da página, mova a `<div>` e mantenha as duas tags `<script>` depois dela.