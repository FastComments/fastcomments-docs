O JavaScript personalizado se aplica a todo o projeto, incluindo todos os workspaces e idiomas. Para exibir comentários apenas em alguns artigos, substitua a função `shouldShowComments` no código da [Etapa 2](#document360-add-javascript). A função recebe o caminho do artigo e retorna `true` para exibir os comentários ou `false` para ocultá-los.

O slug de um artigo é o último segmento de sua URL. Por exemplo, o slug de `docs.example.com/docs/set-up-billing` é `set-up-billing`.

#### Excluir Artigos

[inline-code-attrs-start title = 'Ocultar Comentários em Artigos Selecionados'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Incluir Apenas Artigos Selecionados

[inline-code-attrs-start title = 'Exibir Comentários Apenas em Artigos Selecionados'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Limitar Comentários a um Workspace

Em um projeto com mais de um workspace, a URL do artigo pode conter o slug do workspace, como em `docs.example.com/v1/docs/set-up-billing`. Substitua `/v1/` pelo segmento de caminho do seu workspace:

[inline-code-attrs-start title = 'Exibir Comentários em um Workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

As `Code inclusion/exclusion conditions` em `Connections` > `Integrations` se aplicam às integrações. Elas não se aplicam ao código na aba `JavaScript`.