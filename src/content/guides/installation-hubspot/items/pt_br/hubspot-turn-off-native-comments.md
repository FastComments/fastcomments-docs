Os comentários do blog da HubSpot são ativados ou desativados por blog nas configurações do blog. Desative-os antes de adicionar o FastComments para que os posts não exibam dois formulários de comentários.

1. Na sua conta HubSpot, clique no ícone de configurações na barra de navegação superior.
2. Na barra lateral esquerda, vá para `Content` > `Blog`.
3. Se a conta tiver mais de um blog, selecione o blog no menu suspenso `Current view`.
4. Clique na aba `Comments`.
5. Desative a opção `Turn on commenting`.
6. Clique em `Save`.

Editar as configurações do blog requer a permissão de configurações do site (Website settings) na HubSpot.

Os templates de posts do blog da HubSpot exibem o módulo de comentários nativo dentro de um bloco `{% if group.allow_comments %}`, portanto o formulário de comentários nativo não é mais renderizado depois que os comentários são desativados para o blog.