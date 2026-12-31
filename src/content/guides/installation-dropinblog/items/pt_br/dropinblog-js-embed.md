O Smart Snippet funciona em sites que adicionam o DropInBlog com seu embed JS, o `Blog Script` e o `Blog Container` de `Code & Layout` no DropInBlog. Este é o método recomendado, porque o DropInBlog posiciona a seção de comentários diretamente após o conteúdo do post.

Um site que usa o embed JS pode, em vez disso, adicionar o código do FastComments à sua própria página, ao lado do código do DropInBlog. Use isso quando a seção de comentários precisar ser colocada fora do contêiner do blog, por exemplo, em uma parte do layout da página que o DropInBlog não renderiza. Não use os dois métodos, ou a seção de comentários será adicionada duas vezes.

O DropInBlog exibe a lista de posts e cada post na mesma página, e abre um post adicionando `?p=` e o slug do post ao endereço. O código a seguir só carrega a seção de comentários quando o endereço contém `?p=`, então a lista de posts e as páginas de categoria não exibem uma. Se o blog usa o SEO Supercharger do DropInBlog para URLs de post limpos, os endereços não contêm `?p=`, então use o Smart Snippet em vez disso.

Cole o código no HTML da página do blog, diretamente após o `Blog Container`:

[inline-code-attrs-start title = 'Embed JS do DropInBlog com FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

A primeira linha é o `Blog Container` que já está na página. Mantenha o `Blog Script` do DropInBlog onde ele está.

Com este método, a seção de comentários aparece abaixo de tudo que o DropInBlog renderiza para o post, incluindo o link `Back to Blog` e os posts relacionados. Para exibi-la diretamente após o conteúdo do post, use o Smart Snippet.