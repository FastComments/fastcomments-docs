Crie um template que contenha apenas o código do widget, para que vários tipos de página possam usá-lo. Em um projeto criado com `wagtail start mysite`, os templates de todo o projeto ficam em `mysite/templates/`. Crie `mysite/templates/includes/fastcomments.html` com o seguinte conteúdo:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido no [snippet de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se sua conta FastComments estiver na região da UE, carregue o script de `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto de configuração.

#### Valores no Template

- `page.pk` é o ID da página. Ele é usado como [urlId](/guide-customizations-and-configuration.html#url-id), que identifica a thread de comentários. A thread permanece vinculada à página quando seu slug muda.
- `fullpageurl` gera a URL absoluta da página. O FastComments a usa em e-mails de notificação e links de moderação.
- `page.title` é armazenado junto com a thread para uso nas ferramentas de moderação.

O filtro `stringformat:"s"` gera o ID sem formatação de números. Com a configuração `USE_THOUSAND_SEPARATOR` do Django ativada, `{{ page.pk }}` pode ser renderizado como `1,234`, o que alteraria a identidade da thread. O filtro `escapejs` escapa aspas e outros caracteres para que um título ou URL não possa quebrar a string JavaScript.

#### Hostname do Site

O Wagtail constrói a URL absoluta a partir do `Hostname` e da `Port` do registro do site, que é editado no admin do Wagtail em `Settings` → `Sites`. Um novo projeto Wagtail tem um registro de site com o hostname `localhost`. Defina o hostname como seu domínio e defina a porta como `443` se o site usar HTTPS. Com qualquer outra porta, o Wagtail gera URLs que começam com `http://`.

O Wagtail não retorna URL para uma página que não pertence a nenhum registro de site. O template omite `url` nesse caso.

#### Previews

O Wagtail define `request.is_preview` como true quando um editor visualiza uma página, e o template não gera o widget nos previews. Uma nova página que ainda não foi salva não tem ID, então seu preview não tem thread para carregar. Use a página publicada para verificar o widget.