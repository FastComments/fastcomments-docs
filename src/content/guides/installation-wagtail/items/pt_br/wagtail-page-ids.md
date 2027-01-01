O tópico de comentários é identificado pelo ID da página do Wagtail, então o tópico segue o registro da página.

- Mover uma página, ou alterar seu slug, mantém seu ID. A página mantém seus comentários.
- Copiar uma página cria uma nova página com um novo ID. A cópia começa com um tópico vazio, e a página original mantém seus comentários.
- Um alias de uma página é uma página separada com seu próprio ID. Ela tem seu próprio tópico.

#### Páginas Traduzidas

No Wagtail, cada tradução de uma página é uma página separada com seu próprio ID. Por padrão, cada tradução, portanto, tem seu próprio tópico de comentários.

As traduções da mesma página compartilham o mesmo valor de `translation_key`, um UUID. O módulo `simple_translation` do Wagtail mantém esse valor quando copia uma página para outro idioma. Para exibir um único tópico de comentários em todas as traduções de uma página, use a chave de tradução como `urlId` em `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Um Tópico para Todas as Traduções'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

O Wagtail atribui um novo `translation_key` a uma página quando ela é copiada no explorador de páginas, então uma cópia ainda tem seu próprio tópico.

Escolha o valor antes que o site tenha comentários. Alterar o `urlId` em um site ativo faz com que cada página carregue um tópico diferente, e os comentários nos tópicos existentes não são mais exibidos.