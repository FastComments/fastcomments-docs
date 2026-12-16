O mesmo código pode ser colado sem alterações em todas as páginas que precisam de comentários. Cada página recebe seu próprio tópico de comentários, identificado pelo endereço da página.

O Neocities serve um arquivo HTML sem sua extensão `.html` e redireciona `/about.html` para `/about`. Portanto, uma página tem um endereço e um tópico.

O Neocities não possui templates de página, então o código é adicionado a cada arquivo HTML separadamente. Um site construído com um gerador de sites estáticos e enviado ao Neocities pode colocar o código uma única vez no arquivo de layout do gerador.

## Mantendo um Tópico Quando um Arquivo é Renomeado

Renomear ou mover um arquivo altera o endereço da página. A página então exibe um novo tópico vazio, e os comentários existentes permanecem vinculados ao endereço antigo.

Para manter os comentários vinculados a uma página independentemente do nome do arquivo, defina um `urlId` fixo:

[inline-code-attrs-start title = 'Código FastComments do Neocities Com um urlId Fixo'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Use um `urlId` diferente em cada página. Páginas que usam o mesmo `urlId` exibem o mesmo tópico. Consulte [Como os Comentários São Vinculados a Páginas e Artigos](/guide-customizations-and-configuration.html#url-id) para mais detalhes.