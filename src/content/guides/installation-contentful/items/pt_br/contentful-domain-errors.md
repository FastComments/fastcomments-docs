O widget pode exibir um erro de autorização como o seguinte:

<div class="screenshot white-bg">
    <div class="title">Configuração de Domínio Ausente</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuração de Domínio Ausente" />
</div>

Este erro significa que o domínio da página não está na lista de domínios permitidos para sua conta FastComments.

Adicione o domínio do frontend que renderiza suas entradas do Contentful na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Os próprios domínios do Contentful não precisam ser adicionados, porque o widget é executado nas páginas do frontend. Se o site também for servido a partir de outros domínios, como ambientes de staging ou deployments de preview, adicione esses domínios também.