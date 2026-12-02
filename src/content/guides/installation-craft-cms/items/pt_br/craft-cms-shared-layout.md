Quando várias seções compartilham um template de layout, o widget pode ser adicionado ao layout uma única vez, em vez de a cada template de entrada. O layout também é renderizado para templates que não pertencem a uma entrada, então envolva o código em uma verificação da variável `entry`:

[inline-code-attrs-start title = 'Trecho de Layout do Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

O Craft fornece a variável `entry` quando renderiza uma requisição para a URL de uma entrada. Isso inclui entradas em seções únicas (singles), como uma página inicial construída como single, então essas páginas também exibem o widget. Para limitar os comentários a seções específicas, adicione o widget aos templates dessas seções conforme descrito em [Adicionar o Widget ao Template de Entrada](#craft-cms-add-widget) em vez disso.

Um template que atribui sua própria variável chamada `entry` com `{% set %}` também passa nessa verificação.

Use este método ou o método por seção, não ambos, para que o widget não seja exibido duas vezes na mesma página.