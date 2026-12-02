Frontends que renderizam HTML a partir de um template, ou que não usam uma biblioteca de framework do FastComments, podem carregar o widget com o script FastComments VanillaJS. O template escreve o `sys.id` da entrada em um atributo `data-entry-id` no contêiner do widget, e o script o passa ao widget como `urlId`.

Adicione o seguinte ao template que renderiza uma entrada, na posição onde os comentários devem aparecer. Substitua `ENTRY_ID` pela expressão do template que gera o `sys.id` da entrada.

[inline-code-attrs-start title = 'Código FastComments para Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Se você estiver logado no FastComments, o snippet acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Para contas na região da UE, carregue o script de `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto de configuração.

Em um aplicativo de página única que busca entradas no navegador com a biblioteca `contentful`, passe `entry.sys.id` diretamente para `urlId` em vez de lê-lo de um atributo.

O FastComments também possui bibliotecas para outros frameworks de frontend. Cada uma delas aceita uma opção `urlId` que recebe o ID da entrada da mesma forma:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)