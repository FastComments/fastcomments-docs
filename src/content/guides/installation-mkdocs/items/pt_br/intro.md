Este guia adiciona o widget de comentários ao vivo da FastComments a um site de documentação construído com MkDocs.

O MkDocs não inclui um sistema de comentários. O widget é adicionado com a configuração `theme.custom_dir`, que sobrescreve templates individuais do tema a partir de uma pasta no seu projeto. O tema instalado não é editado.

As instruções dependem do tema definido no `mkdocs.yml`:

- Para Material for MkDocs (`name: material`), comece com [Passo 1: Configurar a Pasta de Overrides](#mkdocs-material-step-1).
- Para os temas incluídos no MkDocs (`name: mkdocs` e `name: readthedocs`), veja [Adicionar Comentários aos Temas mkdocs e readthedocs](#mkdocs-built-in-themes).

Os mantenedores do Material for MkDocs anunciaram que o tema chegará ao fim de vida em 5 de maio de 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Os passos deste guia se aplicam à versão 9.

Este guia requer uma conta FastComments. [Você pode criar uma conta aqui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)