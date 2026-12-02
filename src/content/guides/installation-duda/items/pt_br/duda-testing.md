As diretrizes de código personalizado da Duda recomendam criar um backup do site antes de adicionar código personalizado e testar o código em uma página de teste separada primeiro.

A pré-visualização da Duda roda sobre HTTPS. O código do FastComments carrega seu script sobre HTTPS, então é compatível com a pré-visualização e o editor.

Para visualizar uma página fora do iframe do editor, altere o link do editor para o seguinte formato, onde `xxxxx` é o identificador do site do seu link do editor:

[inline-code-attrs-start title = 'URL de pré-visualização da Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Os tópicos de comentários são identificados pela URL da página. Um tópico criado a partir de uma URL de pré-visualização é separado do tópico na página publicada, portanto verifique o resultado final no site publicado.

O Suporte da Duda não oferece suporte para problemas com código personalizado. Para problemas com o widget de comentários, entre em contato com o suporte do FastComments.