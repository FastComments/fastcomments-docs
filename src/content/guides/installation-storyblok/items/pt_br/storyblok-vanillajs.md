Frontends que renderizam HTML a partir de um template, ou que não usam uma biblioteca de framework do FastComments, podem carregar o widget com o script FastComments VanillaJS. O template grava o `uuid` da história em um atributo `data-story-uuid` no contêiner do widget, e o script o passa para o widget como `urlId`.

Adicione o seguinte ao template que renderiza uma história, na posição onde os comentários devem aparecer. Substitua `STORY_UUID` pela expressão do template que gera o `uuid` da história.

[inline-code-attrs-start title = 'Código FastComments para Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Se você estiver autenticado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Para contas na região da UE, carregue o script de `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto de configuração.

Em uma aplicação de página única que busca histórias no navegador, passe `story.uuid` diretamente para `urlId` em vez de lê-lo de um atributo. O `@storyblok/api-client` suporta as versões atuais do Chrome, Edge, Firefox e Safari.

O FastComments também possui bibliotecas para outros frameworks de frontend. Cada uma delas aceita uma opção `urlId` que recebe o UUID da história da mesma forma:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)