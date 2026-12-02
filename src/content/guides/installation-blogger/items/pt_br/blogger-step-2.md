No código do tema, localize a tag `<data:post.body/>`. O Blogger substitui essa tag pelo conteúdo de cada postagem. Cole o código a seguir diretamente depois dela:

[inline-code-attrs-start title = 'Código do FastComments para o Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Quando você estiver logado no FastComments, o snippet conterá o seu tenant ID no lugar de `demo`. Se ele ainda mostrar `tenantId: 'demo'`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

Clique em `Save` para salvar o tema.

O código funciona da seguinte forma:

- `<b:if cond='data:blog.pageType == "item"'>` limita o widget às páginas de postagens individuais. O Blogger informa um tipo de página `item` para páginas de postagens, `index` para a página inicial e `archive` para páginas de arquivo, de modo que o widget não é renderizado em páginas que listam várias postagens.
- Os atributos `expr:` gravam o ID da postagem, o permalink e o título no elemento contêiner. `data:post.id` é o ID numérico da postagem e é usado como `urlId`, de forma que o tópico de comentários permaneça vinculado à postagem mesmo que o permalink dela mude. `data:post.url` é armazenado como o link para a postagem nas notificações e nas ferramentas de moderação.
- Os temas do Blogger são documentos XML. As linhas `//<![CDATA[` e `//]]>` marcam o script como dados de caractere para que o parser do tema não tente interpretá-lo como marcação.

Se o tema contiver `<data:post.body/>` mais de uma vez, adicione o código depois de apenas uma delas. O widget é renderizado no primeiro elemento com o id `fastcomments-widget` da página.

Abra qualquer postagem publicada para confirmar que o widget de comentários aparece abaixo do conteúdo da postagem.