Um template de Single Post criado no Theme Builder do Elementor substitui o template do tema para os posts aos quais se aplica. A seção de comentários do tema não faz parte de um template do Elementor, então o template precisa do widget Post Comments do Elementor. O Theme Builder e o widget Post Comments exigem o Elementor Pro.

#### Adicionar o Widget Post Comments

1. No admin do WordPress, vá para `Elementor > Theme Builder`.
2. Selecione o template de Single Post e clique em `Edit`. Para criar um template, clique no sinal de mais ao lado de `Single Post`.
3. Arraste o widget `Post Comments` do painel de widgets para a posição onde os comentários devem aparecer, como abaixo do widget `Post Content`.
4. Na aba `Content` do widget, deixe `Skin` definido como `Theme Comments` e `Source` definido como `Current Post`.
5. Clique em `Publish`. Para um novo template, adicione uma condição de exibição que selecione os posts aos quais ele se aplica e clique em `Save & Close`.

`Theme Comments` é o único skin que o widget possui. Ele gera o template de comentários do WordPress, que o plugin FastComments substitui pelo widget do FastComments. Com `Source` definido como `Current Post`, cada post exibe sua própria thread de comentários. Com `Source` definido como `Custom`, todo post que usa o template exibe a thread do único post que você selecionar.

Abra um post publicado para verificar o resultado. Adicione apenas um widget Post Comments a um template, pois o plugin exibe um widget de comentários por página.

#### Se o Template Não For Aplicado

Um template de Single Post se aplica apenas a posts que usam `Default Template` nas configurações de página. Posts definidos como Canvas, Full Width ou outro template não o utilizam, mesmo que correspondam às condições de exibição ([Criar um template de Single Post](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).