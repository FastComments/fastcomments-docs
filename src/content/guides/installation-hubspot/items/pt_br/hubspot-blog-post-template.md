Um template de post de blog codificado (um arquivo de template anotado com `templateType: blog_post`) pode renderizar o widget com HubL. Este método define `urlId` como o ID do post, que permanece o mesmo quando o slug da URL do post muda.

Criar e editar templates no gerenciador de design requer a permissão Design tools no HubSpot.

1. Na sua conta HubSpot, vá para `Content` > `Design Manager`. Se sua conta exibir um menu `More`, vá para `More` > `Content` > `Design Manager`.
2. No localizador, clique no template de post de blog usado pelo seu blog. O template será exibido no editor de código.
3. Encontre o bloco que gera o módulo de comentários do HubSpot. No tema boilerplate do HubSpot, ele se parece com isto:

[inline-code-attrs-start title = 'Módulo de Comentários do HubSpot em um Template de Post de Blog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

4. Substitua esse bloco pelo trecho abaixo. Se o template não tiver um bloco de comentários, adicione o trecho após o elemento que gera `content.post_body`.

[inline-code-attrs-start title = 'Trecho do Template de Post de Blog do HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

5. Use o menu suspenso `Preview` para verificar o template e, em seguida, clique em `Publish changes`.

Substitua `demo` pelo seu tenant ID, que é exibido no [trecho de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

O trecho usa estas variáveis HubL:

- `content.id`: o ID exclusivo do post do blog. Ele é usado como o [urlId](/guide-customizations-and-configuration.html#url-id), para que cada post tenha seu próprio thread.
- `content.absolute_url`: a URL completa do post. O FastComments a usa para criar links para o post a partir de e-mails de notificação e da página de moderação.
- `content.name`: o título do post, armazenado junto com o thread para uso nas ferramentas de moderação.

O filtro `escape_js` escapa os valores para que aspas em um título ou URL não quebrem a string JavaScript.

Se o template de post de blog pertencer a um tema que não pode ser editado diretamente, como um tema instalado do marketplace do HubSpot, a [documentação de child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) do HubSpot descreve como criar um child theme e sobrescrever os templates do tema pai. O número de child themes que uma conta pode ter depende da sua assinatura do HubSpot.