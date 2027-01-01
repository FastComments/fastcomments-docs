Este guia adiciona o widget de comentários ao vivo do FastComments aos artigos de um site construído com Pelican.

O Pelican gera páginas estáticas e não armazena comentários. Seu tema padrão, `notmyidea`, tem suporte integrado ao Disqus. Se o seu site o utiliza, consulte [Remover Comentários do Disqus](#pelican-remove-disqus).

O método deste guia usa a configuração `THEME_TEMPLATES_OVERRIDES` do Pelican para estender o template de artigos do tema a partir de uma pasta no seu projeto. O tema instalado não é editado, então a alteração é mantida quando o tema é atualizado.

Este guia requer uma conta FastComments. [Você pode criar uma conta aqui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)