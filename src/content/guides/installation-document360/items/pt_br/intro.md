Este guia adiciona o widget de comentários ao vivo da FastComments aos artigos de um site de base de conhecimento Document360, usando a configuração de JavaScript personalizado do site.

Um site de base de conhecimento Document360 é uma aplicação de página única. Quando um leitor abre outro artigo, apenas o conteúdo do artigo é substituído, e a página não é recarregada. O código deste guia roda no evento `articleload` do Document360, para que cada artigo exiba seu próprio tópico de comentários.

Adicionar JavaScript personalizado requer uma conta de usuário com acesso de nível administrador ao portal da base de conhecimento.

O Document360 possui integrações integradas para os sistemas de comentários Disqus e Commento. Se um deles estiver ativado, desative-o conforme descrito em [Passo 1](#document360-turn-off-existing-comments).

Este guia requer uma conta FastComments. [Você pode criar uma conta aqui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)