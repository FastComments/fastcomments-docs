Abra o template de entrada e adicione o seguinte código onde os comentários devem aparecer, geralmente após o corpo da entrada.

[inline-code-attrs-start title = 'Snippet do Template de Entrada do Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido no [snippet de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se o template estende um layout com `{% extends %}`, coloque o código dentro do `{% block %}` que gera o conteúdo da página. O Twig não permite que um template que estende outro template gere conteúdo fora de blocos.

O snippet usa estas propriedades da entrada:

- `entry.id`: o ID do elemento da entrada. Ele é usado como [urlId](/guide-customizations-and-configuration.html#url-id), para que a thread permaneça vinculada à entrada quando o slug ou o `Entry URI Format` da seção mudar.
- `entry.url`: a URL completa da entrada. O FastComments a usa para criar links para a entrada a partir dos e-mails de notificação e da página de moderação.
- `entry.title`: o título da entrada, armazenado junto com a thread para uso nas ferramentas de moderação.

O filtro `e('js')` escapa os valores para que aspas em um título ou URL não quebrem a string JavaScript.

Salve o template e carregue uma entrada da seção. O widget de comentários aparecerá onde o código foi adicionado.