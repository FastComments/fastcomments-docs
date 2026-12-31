O editor de snippet é aberto. Acima da área de conteúdo, selecione `Code View` e cole o seguinte código na área de conteúdo:

[inline-code-attrs-start title = 'Snippet Inteligente FastComments do DropInBlog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Quando você estiver logado no FastComments, o snippet conterá seu tenant ID no lugar de `demo`. Se ele ainda mostrar `tenantId: 'demo'`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

Em `Snippet Name` à direita, insira um nome como `FastComments`. O nome é exibido apenas dentro do DropInBlog. Deixe `Active` ativado.

<div class="screenshot white-bg">
    <div class="title">Código do FastComments no Editor de Snippet</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="O código do FastComments colado no Code View do editor de Snippet Inteligente do DropInBlog" />
</div>

Quando o snippet é salvo, o editor reformata o código e adiciona um `<br>` dentro do `<div>`. Isso não afeta a seção de comentários.