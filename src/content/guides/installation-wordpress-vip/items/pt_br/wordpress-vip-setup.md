Execute a configuração no ambiente de produção, porque o banco de dados dele contém os comentários atuais do site.

No admin do WordPress, clique em `FastComments` no menu. A configuração requer um usuário com a capacidade `manage_options`, como um administrador. Ela pergunta se sua conta está na UE, conecta o site a uma conta FastComments e pode enviar os comentários existentes do WordPress do site. Mantenha a página de configuração aberta até que o upload termine. Cada etapa da configuração é descrita no [guia do WordPress](/guide-installation-wordpress.html).

Se o site ainda não foi lançado, defina o domínio personalizado dele como o domínio principal antes de executar a configuração. O plugin registra o endereço do site quando ele é conectado, e uma alteração posterior de endereço pausa a sincronização até que um administrador a confirme. Veja [Ambientes e Sincronização de Dados](#wordpress-vip-environments).

#### Comentários Nativos do WordPress

Após a conclusão da configuração, o widget do FastComments é exibido no lugar da seção de comentários do tema. Requisições a `wp-comments-post.php` e a criação de comentários através da REST API do WordPress são rejeitadas com uma resposta `403`. Os comentários são moderados no FastComments, e o item `Comments` no menu do admin do WordPress é substituído por `FastComments`.

Plugins de spam que filtram o formulário de comentários nativo do WordPress, como o Akismet, não verificam comentários publicados através do FastComments. O FastComments tem sua própria [detecção de spam](/guide-moderation.html#spam-detection).

Uma postagem com `Allow comments` desativado no WordPress exibe seus comentários existentes como somente leitura se o tema renderizar o template de comentários para essa postagem.