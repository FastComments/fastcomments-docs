#### Como os Comentários Aparecem em Seus Cursos

Assim que a integração LTI estiver habilitada e o External App instalado, o FastComments funciona automaticamente com base nas placements que você configurou:

#### Assignment View

Se a placement **Assignment View** estiver habilitada, os comentários aparecem automaticamente abaixo de cada assignment no curso. Alunos e instrutores veem uma seção de comentários encadeados quando visualizam um assignment. Nenhuma configuração extra é necessária por assignment.

Cada assignment recebe seu próprio thread de comentários separado.

#### Rich Content Editor Button

Se a placement **Editor Button** estiver habilitada, os instrutores podem adicionar o FastComments a qualquer conteúdo que use o Rich Content Editor:

1. Edite uma **Page**, **Quiz** ou **Announcement**.
2. Na barra de ferramentas do Rich Content Editor, clique no botão **FastComments**.
3. Escolha um estilo de comentário: **Comments**, **Collab Chat** ou **Collab Chat + Comments**. Para os estilos Collab Chat, dê um título à leitura e cole seu texto. Veja [Estilos de Comentário](#canvas-lms-commenting-styles).
4. Clique em **Add**. O FastComments é incorporado ao conteúdo.
5. Salve a página.

Quando os alunos visualizarem a página, o FastComments incorporado carregará com um thread exclusivo daquela página.

**Vendo um link do FastComments em vez disso?** Antes de dezembro de 2026, o botão do editor inseria um link para a discussão em vez de incorporá-la. Esses links ainda funcionam: os alunos podem abrir a discussão a partir deles. Para incorporá-la na página, adicione o FastComments novamente com o botão do editor. O thread incorporado é um novo, então mantenha o link antigo se ele já tiver uma discussão que os alunos ainda devam encontrar.

#### Modules

Os instrutores também podem adicionar o FastComments como um item de módulo, que é a maneira usual de atribuir uma leitura com Collab Chat:

1. Abra a página **Modules** do curso.
2. Clique em **+** em um módulo para adicionar um item e escolha **External Tool**.
3. Clique em **FastComments** na lista.
4. Escolha um estilo de comentário e, para o Collab Chat, dê um título à leitura e cole seu texto. Clique em **Add**.
5. Clique em **Add Item**. Publique o item quando estiver pronto para que os alunos o vejam.

O Canvas mostra o título da página do item do módulo a partir do título da leitura. Os alunos abrem o item e veem a leitura, com o Collab Chat anexado a ela.

**O FastComments não aparece listado em External Tool?** A placement de item de módulo foi adicionada em dezembro de 2026. O Canvas lê as placements de uma ferramenta quando a Developer Key é salva, então chaves criadas antes disso oferecem apenas as placements Assignment View e Editor Button. Um administrador do Canvas pode adicioná-la abrindo **Admin > Developer Keys**, editando a chave do FastComments e salvando-a novamente para que o Canvas recarregue a configuração a partir da sua Configuration URL. Se o FastComments foi instalado por meio de Dynamic Registration antes disso, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">entre em contato conosco</a> e nós o ajudaremos a adicionar a placement. Enquanto isso, o Editor Button já oferece todos os estilos de comentário.

#### SSO Automático

Em todas as placements, os alunos são autenticados automaticamente por meio de suas contas do Canvas. Nomes, e-mails e avatares são sincronizados através do launch LTI; nenhum login separado é necessário.

#### Restringir Acesso Público (Recomendado)

Por padrão, os dados de comentários do FastComments são publicamente legíveis. Qualquer pessoa que adivinhe a URL de um thread ou um endpoint de API pode visualizar seus comentários, mesmo fora do Canvas. Para discussões de cursos, você quase certamente desejará restringir a visualização apenas aos alunos matriculados.

Abra sua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalização do widget</a> e crie uma regra com **Require SSO To View Comments** habilitado e, em seguida, defina o nível de segurança como **Secure SSO** para que os threads só possam ser carregados através do launch LTI assinado.

Veja [Protegendo Threads de Comentários com Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para o passo a passo completo, incluindo como limitar a regra a um único domínio ou página.