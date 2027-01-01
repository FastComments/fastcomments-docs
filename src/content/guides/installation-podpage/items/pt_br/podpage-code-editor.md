O editor visual do Podpage pode reescrever HTML escrito à mão quando uma página é salva. O Podpage descreve a visualização de código-fonte `<>` como adequada para embeds e pequenos trechos de código, e fornece um editor de código para páginas onde o HTML deve permanecer exatamente como foi escrito.

Se o widget parar de aparecer depois que a página for editada, o editor visual pode ter alterado o código do FastComments. Para evitar isso, mude a página para o editor de código:

1. No painel do Podpage, vá para `Pages`, abra a página personalizada e clique em `Edit Page`.
2. Clique em `Switch to the code editor` no topo do editor. O Podpage salva a página e a reabre no editor de código.
3. Verifique se o código do FastComments está completo e cole-o novamente se não estiver.
4. Clique em `Save`.

Voltar ao editor visual pode fazer com que ele reescreva ou remova partes do HTML da página na primeira vez que a página for salva.

#### Páginas Canvas

Uma página personalizada com seu `Page Style` definido como `Canvas` não tem coluna de conteúdo, então o widget preenche toda a largura da página. As páginas do Podpage carregam o Bootstrap 4, então o widget pode receber a largura de conteúdo padrão ao colocar o código do FastComments dentro de um elemento com a classe `container`:

[inline-code-attrs-start title = 'Container para uma Página Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Cole o código do FastComments aqui -->
</div>
[inline-code-end]