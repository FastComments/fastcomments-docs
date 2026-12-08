As configurações do plugin ficam em `System > Manage > Plugins > Content - FastComments`. Os módulos usam o Tenant ID, a região e as configurações de SSO do plugin, então este é o único lugar onde precisam ser inseridos.

<div class="screenshot white-bg">
    <div class="title">Configurações do Plugin</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Configurações do Plugin" />
</div>

## Aba Plugin

| Configuração | Descrição |
|---|---|
| **Tenant ID** | Seu Tenant ID do FastComments, disponível em [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obrigatório. |
| **API Secret** | Disponível na mesma página. Necessário para SSO Seguro, sincronização de páginas e e-mails de autores. |
| **Data Region** | **United States** para contas em fastcomments.com, **European Union** para contas em eu.fastcomments.com. **Custom** exibe os campos CDN URL e Site URL para uma implantação dedicada. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments ou Image Chat. Veja Estilos de Comentários. |
| **Comment Counts in Listings** | Exibe a contagem de comentários de cada artigo nas visualizações de categoria, blog, destaques e arquivo. |

## Aba Where to Show

| Configuração | Descrição |
|---|---|
| **Who Sees Comments** | O nível de acesso de visualização que um visitante precisa para ver comentários e contagens. O padrão é Public. |
| **Categories** | Todas as categorias, apenas as categorias selecionadas, ou todas exceto as categorias selecionadas. As subcategorias não são incluídas automaticamente. |

Use **Who Sees Comments** para restringir os comentários a um grupo de usuários. A própria configuração **Access** do plugin, na coluna à direita, deve permanecer Public, porque os webhooks do FastComments acessam o site como convidado.

Cada artigo pode sobrescrever essas regras na sua aba FastComments no editor de artigos. Veja Configurações por Artigo.

## Identificadores de thread

A thread de comentários de cada artigo é identificada por `joomla-article-<id>`, usando o ID numérico do artigo, de modo que a thread permaneça a mesma quando o título, alias ou categoria do artigo mudar. A URL da página enviada com a thread é a URL canônica do artigo, sem parâmetros de rastreamento como `utm_source`.

<sup>Nota!</sup> O widget de comentários é renderizado apenas na visualização de artigo único. As visualizações de categoria, blog, destaques e arquivo exibem uma contagem de comentários quando **Comment Counts in Listings** está ativado.