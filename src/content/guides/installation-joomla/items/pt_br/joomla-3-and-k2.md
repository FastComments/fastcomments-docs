Sites que ainda executam Joomla 3.9 ou 3.10 usam um pacote separado, FastComments for Joomla 3. Ele tem os mesmos recursos, configurações e identificadores de thread do pacote para Joomla 4.4 e posteriores, e também substitui os comentários do próprio K2 nos itens do K2.

Requer Joomla 3.9 ou 3.10 e PHP 5.6 ou posterior. O K2 é opcional.

## Instalar o pacote do Joomla 3

1. Baixe `pkg_fastcomments-joomla3-<version>.zip` na [última versão para Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. No administrador do Joomla, vá para `Extensions > Manage > Install` e faça upload do ZIP.
3. Siga o link na mensagem de confirmação para as configurações de **Content - FastComments**, insira seu Tenant ID e salve.

O pacote instala o plugin **Content - FastComments**, um plugin **K2 - FastComments** e os mesmos quatro módulos. Ambos os plugins são habilitados na instalação. Novas versões aparecem em `Extensions > Manage > Update`.

## Itens do K2

Com o K2 instalado, o FastComments aparece no lugar dos comentários do próprio K2 em cada item do K2, e as contagens de comentários aparecem nas listagens do K2. O plugin do K2 usa as configurações de **Content - FastComments** e segue as opções de **Comments** do próprio K2 para cada categoria e item: um item com comentários desativados não recebe widget nem contagem. A sincronização de páginas e os e-mails de autores funcionam para itens do K2 como funcionam para artigos.

A aba **K2** de **Content - FastComments** define o identificador de thread de cada item. **Item ID**, o padrão, nomeia a thread com o ID puro do item do K2, como `9263`. Os plugins do K2 para Disqus e JComments usam o mesmo identificador. **k2-item-ID** o nomeia como `k2-item-9263` em vez disso.

## Migrando comentários do K2 do Disqus

Se seus itens do K2 usavam o plugin do Disqus, mantenha **K2 Thread Identifier** em **Item ID**. Em seguida, importe seu export do Disqus em [Import](https://fastcomments.com/auth/my-account/manage-data/import) na sua conta FastComments e marque **Use Disqus Identifiers instead of page URLs**. Cada item do K2 então mostrará seus antigos comentários do Disqus.

## Atualizando para Joomla 4.4 ou posterior

O pacote do Joomla 3 continua funcionando após o núcleo do site ser atualizado para o Joomla 4.4, e o Joomla então oferece o pacote para Joomla 4.4 e posteriores em `System > Update > Extensions`. Você também pode [baixá-lo](https://github.com/FastComments/fastcomments-joomla/releases/latest) e instalá-lo sobre o pacote do Joomla 3. Ele mantém as configurações dos plugins, e os artigos mantêm seus identificadores de thread e comentários.

<sup>Atenção!</sup> O K2 funciona apenas no Joomla 3, então os itens do K2 precisam de um novo lar, como artigos do Joomla, antes da atualização. Para manter os comentários de um item após movê-lo, defina o **Thread Identifier** do novo artigo com o identificador antigo do item.

O código-fonte e as versões estão em [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).