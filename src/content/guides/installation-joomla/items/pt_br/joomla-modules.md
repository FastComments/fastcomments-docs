O pacote instala quatro tipos de módulos. O Joomla não os coloca em nenhuma página até que você o faça.

| Módulo | Descrição |
|---|---|
| **FastComments - Widget** | Comentários, chat ao vivo, chat colaborativo ou chat de imagem em qualquer página. |
| **FastComments - Comentários Recentes** | Os comentários mais recentes em todo o seu site. |
| **FastComments - Discussões Recentes** | As páginas com a atividade de discussão mais recente. |
| **FastComments - Páginas Principais** | Suas páginas mais comentadas. |

## Adicionar um módulo

1. Vá para `Content > Site Modules` e clique em `New`.
2. Escolha um dos módulos `FastComments - ...`.
3. Escolha uma posição de template, como uma barra lateral.
4. Use **Menu Assignment** e **Access** para escolher as páginas em que ele aparece e quem pode vê-lo.
5. Salve.

Os módulos usam o Tenant ID, a região e as configurações de SSO do plugin. Comentários Recentes, Discussões Recentes e Páginas Principais podem definir seu próprio Tenant ID, e Comentários Recentes e Discussões Recentes definem o número de itens a serem exibidos (1 a 50). A aba Advanced tem as opções Layout, Module Class e Caching dos módulos principais.

<div class="screenshot white-bg">
    <div class="title">Comentários Recentes em uma Barra Lateral</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Comentários Recentes em uma Barra Lateral" />
</div>

## Módulo Widget

<div class="screenshot white-bg">
    <div class="title">Módulo Widget Configurado como um Chat ao Vivo para Todo o Site</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Módulo Widget Configurado como um Chat ao Vivo para Todo o Site" />
</div>

| Configuração | Descrição |
|---|---|
| **Widget** | Comentários, Chat ao Vivo, Chat Colaborativo, Chat Colaborativo + Comentários ou Chat de Imagem. |
| **Thread Identifier** | Vazio dá a cada página sua própria thread: uma página de artigo usa a thread do artigo, outras páginas usam sua URL. Um valor faz com que todas as páginas em que o módulo aparece compartilhem essa thread, como `site-chat` para um chat ao vivo em todo o site. |
| **Content Selector** | Para Chat Colaborativo e Chat de Imagem, um seletor CSS para o elemento ao qual se anexar. |

O módulo Widget coloca o FastComments em páginas que o plugin não cobre, como páginas de contato, páginas de categoria e componentes de terceiros. Em uma página de artigo, ele pode adicionar um widget diferente à thread do artigo, como um chat ao vivo ao lado dos comentários do plugin. Ele não repete um widget que a página já exibe para a mesma thread, então um módulo de Comentários em um artigo onde o plugin já mostra comentários não renderiza nada.