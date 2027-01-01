Com o Secure SSO, os visitantes que estão autenticados no seu site Django comentam com a conta do site. O [pacote Django do FastComments](/guide-lib-django.html) cria os dados SSO assinados no servidor e gera o widget com uma template tag.

O pacote suporta Django 4.2, 5.0, 5.1 e 5.2, e requer Python 3.10 ou posterior. O Wagtail 8.1 suporta Django 5.2, 6.0 e 6.1, então com o Wagtail 8.1 o pacote se aplica a projetos que usam Django 5.2. Em outras versões do Django, gere os dados SSO no seu próprio código de servidor conforme descrito na [documentação do Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Use o Pacote no Template de Comentários

Instale o pacote e adicione `fastcomments_django` ao `INSTALLED_APPS` conforme descrito na [documentação do pacote](/guide-lib-django.html). Em seguida, adicione a configuração ao seu arquivo de settings:

[inline-code-attrs-start title = 'Configurações do FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` é o seu [segredo de API do FastComments](https://fastcomments.com/auth/my-account/api-secret). Não o exiba em um template ou em JavaScript.

Substitua o conteúdo de `includes/fastcomments.html` pela template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Os links de login e logout do widget usam os padrões de URL do Django chamados `login` e `logout`. Se o seu projeto usa outras URLs, defina `LOGIN_URL` e `LOGOUT_URL` nas configurações `SSO`.

A tag lê o usuário autenticado a partir da requisição. As contas de administrador do Wagtail são usuários do Django, então um editor que está autenticado no admin também comenta com essa conta no site público.

Por padrão, o pacote usa a chave primária do usuário do Django como o ID de usuário do FastComments. A documentação do pacote descreve como mapear o ID, o nome e o avatar para outros campos. Escolha o ID antes do lançamento, porque alterá-lo depois separa os usuários dos seus comentários existentes.

A saída deste template contém dados do usuário autenticado. Não o coloque dentro de um fragmento de template em cache nem sirva-o de um cache de página compartilhado entre usuários.