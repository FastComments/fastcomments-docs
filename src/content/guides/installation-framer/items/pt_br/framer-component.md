A maneira mais fácil de adicionar o FastComments ao Framer é o componente de código do FastComments. Ele não exige código e se dimensiona de acordo com o tópico de comentários, então não há alturas fixas para gerenciar.

1. Abra o [FastComments no Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) e adicione-o ao seu projeto.
2. Arraste o componente para uma página. Para dar a cada postagem de blog ou outro item do CMS seu próprio tópico, arraste-o para o template da página de coleção do CMS.
3. Com o componente selecionado, defina o **Tenant ID** no painel de propriedades à direita. Você pode encontrar seu Tenant ID em [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Adicione o domínio do seu site à sua conta FastComments](https://fastcomments.com/auth/my-account/configure-domains), incluindo seu domínio `framer.website` ou `framer.app` se você usar um, e depois publique seu site.

<div class="screenshot white-bg">
    <div class="title">Propriedades do Componente FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Propriedades do Componente FastComments" />
</div>

O canvas do Framer mostra um placeholder para o componente. O widget ao vivo funciona no Preview e no seu site publicado.

O código-fonte do componente está no [GitHub](https://github.com/FastComments/fastcomments-framer) caso prefira colá-lo manualmente em um novo arquivo de código.