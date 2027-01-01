1. No painel do Podpage, vá para `Pages` e abra a página personalizada que deve ter comentários. Para criar uma nova página, vá para `Pages` > `Add Custom Page` e insira um `Page Title`.
2. No editor de conteúdo da página, clique no botão `<>` para alternar para a visualização do código-fonte HTML.
3. Cole o seguinte código onde os comentários devem aparecer, por exemplo, após o último parágrafo da página:

[code-example-start config = {}; title = 'Código FastComments para Podpage'; code-example-end]

4. Clique em `Save`.
5. Visualize a página no seu site para confirmar que o widget de comentários aparece.

Se você estiver logado no FastComments, o snippet acima contém o seu tenant ID. Se o tenant ID no snippet for `demo`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

Se o `Draft Mode` estiver ativado no editor de páginas, as alterações em uma página existente são salvas em um rascunho. Clique em `Publish` para torná-las visíveis aos visitantes.

O snippet contém tanto o elemento no qual o widget é renderizado quanto o script que o carrega. Não é necessário adicionar nada ao campo `Custom Javascript Code` da página, nem ao painel `Custom Code` de todo o site em `Design` > `Advanced Design`.