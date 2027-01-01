O widget pode exibir um erro de autorização como o seguinte:

<div class="screenshot white-bg">
    <div class="title">Configuração de Domínio Ausente</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configuração de Domínio Ausente" />
</div>

Este erro significa que o domínio da página não está na lista de domínios permitidos para sua conta FastComments.

Adicione o domínio de onde seu site Wagtail é servido na [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta. Se o projeto tiver vários sites em `Settings` → `Sites`, ou um domínio de staging separado, adicione cada domínio que deve carregar comentários.

O widget funciona em `localhost` sem precisar adicioná-lo como um domínio.