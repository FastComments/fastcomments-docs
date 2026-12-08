A extensão FastComments para Joomla adiciona comentários em tempo real, chat ao vivo, chat colaborativo e chat com imagens aos artigos do Joomla. Funciona com Joomla 4.4, 5 e 6. Para sites Joomla 3, incluindo comentários em itens do K2, consulte [Joomla 3 e K2](#joomla-3-and-k2).

A extensão é um pacote único que instala:

- **Content - FastComments**, um plugin que adiciona o widget de comentários aos artigos e contagens de comentários às listas de artigos
- **FastComments - Widget**, um módulo que coloca comentários, chat ao vivo, chat colaborativo ou chat com imagens em qualquer página
- Módulos **FastComments - Recent Comments**, **Recent Discussions** e **Top Pages**
- uma biblioteca compartilhada usada pelo plugin e pelos módulos

<div class="screenshot white-bg">
    <div class="title">Comentários Abaixo de um Artigo do Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Comentários Abaixo de um Artigo do Joomla" />
</div>

## Instale o pacote

1. Baixe `pkg_fastcomments-<version>.zip` na [última versão](https://github.com/FastComments/fastcomments-joomla/releases/latest). Use o ZIP do pacote, não os arquivos "Source code", que não são instaláveis.
2. No administrador do Joomla, vá para `System > Install > Extensions`.
3. Na aba `Upload Package File`, solte o ZIP.

O instalador verifica as versões do Joomla e do PHP, instala todas as partes do pacote e habilita o plugin. A mensagem de confirmação contém um link para as configurações do plugin.

## Atualizações

O pacote registra o servidor de atualização do FastComments. Novas versões aparecem em `System > Update > Extensions` e são instaladas como qualquer outra atualização do Joomla. As configurações são mantidas entre atualizações.

<sup>Nota!</sup> A extensão depende apenas do núcleo do Joomla. Não há outras extensões ou bibliotecas para instalar.