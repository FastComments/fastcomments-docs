As páginas do site e landing pages do Kajabi suportam um bloco de Código Personalizado. O Kajabi executa JavaScript nesse bloco quando ele está envolvido em tags `<script>`, o que o snippet do FastComments inclui.

1. No Dashboard, abra a aba `Website` e abra a página no editor de páginas. As landing pages estão listadas em `Website` > `Landing Pages`.
2. Abra a seção onde os comentários devem aparecer e clique em `Add block`.
3. Selecione `Custom Code`.
4. Cole o seguinte código no campo `Code`.
5. Salve a página.

[code-example-start config = {}; title = 'Código de Comentários para Páginas do Kajabi'; isFunctional = false; code-example-end]

Cada página recebe seu próprio tópico de comentários, identificado pelo endereço da página.

Não cole o snippet na área `Custom Code` da aba `Settings` da página. O Kajabi não aceita tags `<script>` nesse campo.