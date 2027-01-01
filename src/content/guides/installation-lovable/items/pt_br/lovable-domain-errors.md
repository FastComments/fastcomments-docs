O widget pode exibir um erro de autorização como o seguinte:

<div class="screenshot white-bg">
    <div class="title">Configuração de Domínio Ausente</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuração de Domínio Ausente" />
</div>

Esse erro significa que o domínio da página não está na lista de domínios permitidos para sua conta FastComments.

Adicione cada domínio que deve carregar comentários na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta:

- O endereço publicado, que tem o formato `your-app.lovable.app`. Workspaces nos planos Business e Enterprise podem usar endereços do formato `app-name.workspace-subdomain.lovable.app`.
- Seu domínio personalizado, se o app tiver um. A Lovable oferece domínios personalizados em planos pagos. Quando um domínio personalizado é definido como domínio principal, o endereço `lovable.app` e os outros domínios do app redirecionam para ele.
- A pré-visualização, se o widget também deve carregar lá. A pré-visualização tem seu próprio endereço. Abra a pré-visualização em uma nova aba e copie o nome do host da barra de endereços do navegador.

Adicione o nome do host completo, incluindo a parte antes de `lovable.app`. Não adicione apenas `lovable.app`, porque os apps de outros usuários da Lovable são publicados no mesmo domínio.

Se você alterar o subdomínio da URL nas configurações do projeto Lovable, o app publicado mudará para um novo endereço `lovable.app`. Adicione o novo endereço à sua conta FastComments.