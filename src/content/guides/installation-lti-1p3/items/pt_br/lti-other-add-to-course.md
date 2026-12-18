Depois que o FastComments é registrado na plataforma, os instrutores o adicionam ao conteúdo do curso usando os fluxos padrão de ferramenta externa da plataforma. Esta página cobre o Sakai 23.x e o Schoology Enterprise.

#### Restringir o Acesso Público (Recomendado)

Por padrão, os dados de comentários do FastComments são publicamente legíveis em qualquer uma das plataformas. Qualquer pessoa que consiga adivinhar a URL de um thread ou o endpoint da API pode visualizar seus comentários, mesmo fora do Sakai ou do Schoology. Para discussões de curso, você quase certamente desejará restringir a visualização apenas aos alunos matriculados.

Abra sua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalização do widget</a> e crie uma regra com **Require SSO To View Comments** habilitado e, em seguida, defina o nível de segurança como **Secure SSO** para que os threads só possam ser carregados através do launch LTI assinado.

Consulte [Protegendo Threads de Comentários com Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para o passo a passo completo, incluindo como limitar a regra a um único domínio ou página.

#### Sakai

**1. Adicionar o FastComments a um site**

O mantenedor do site habilita a ferramenta por site:

1. Abra o site e clique em **Site Info** na navegação à esquerda.
2. Clique em **Manage Tools**.
3. Role até a lista **External Tools** e ative **FastComments**.
4. Clique em **Continue**, revise a lista de ferramentas e clique em **Finish**.

O FastComments agora aparece como um item da navegação à esquerda no site.

**2. Reordenar a entrada da navegação à esquerda**

Vá para **Site Info** > **Tool Order**. Arraste **FastComments** para a posição desejada e clique em **Save**. Você também pode renomear o rótulo da navegação e ocultá-lo dos alunos nesta tela.

**3. Incorporar inline em uma página de Lessons**

Para colocar o FastComments diretamente dentro de uma página de Lessons em vez de como uma ferramenta standalone na navegação à esquerda:

1. Abra a ferramenta **Lessons** no site.
2. Clique em **Add Content** > **Add External Tool**.
3. Selecione **FastComments** na lista.
4. Se o FastComments anunciou Deep Linking durante o registro, o Sakai abre o seletor de estilo de comentários do FastComments: mantenha **Comments**, ou escolha **Collab Chat** (ou **Collab Chat + Comments**) e cole uma leitura, depois clique em **Add**. Se o Deep Linking não foi anunciado, o Sakai insere um link de launch padrão com comentários.
5. Salve o item de Lessons.

Cada instância incorporada tem seu próprio thread, com escopo definido para aquele resource link.

**4. Ajustes de permissões para acesso dos alunos**

O Sakai controla os launches de ferramentas externas através de Realms. Para confirmar que os alunos podem iniciar o FastComments:

1. Entre como administrador do Sakai e abra **Administration Workspace** > **Realms**.
2. Abra o realm relevante (por exemplo, `!site.template.course` ou o realm do site específico).
3. Confirme que o papel `access` tem `lti.launch` habilitado e que as permissões do papel no grupo **external.tools** estão concedidas.
4. Salve o realm.

Para substituições no nível do site, o mantenedor pode ajustar a visibilidade da ferramenta por papel em **Site Info** > **Tool Order**, ocultando ou exibindo o FastComments por papel.

**5. O que os alunos veem**

Os alunos clicam no item do FastComments na navegação à esquerda (ou rolam até o bloco incorporado de Lessons) e chegam diretamente à visualização de comentários em thread. O SSO é automático: o Sakai envia a identidade do usuário no launch LTI e o FastComments o autentica sob sua conta do Sakai.

Mapeamento de papéis:

- `Instructor` do Sakai -> moderador do FastComments
- `Admin` do Sakai (admin no Administration Workspace) -> admin do FastComments
- `Student` / `access` do Sakai -> comentarista do FastComments

**6. Armadilhas do Sakai**

- **Ferramenta não visível no Manage Tools.** Se o FastComments não aparecer na lista External Tools, o administrador do Sakai precisa abrir o registro de ferramentas (**Administration Workspace** > **External Tools** > **FastComments**) e definir **Stealthed** como `false`. Ferramentas stealthed ficam ocultas do seletor Manage Tools por site.
- **Launches quebrando em navegadores com sessão compartilhada.** O token CSRF do portal do Sakai está vinculado à sessão do navegador. Se um aluno estiver autenticado em dois sites do Sakai em abas diferentes ou tiver uma sessão obsoleta, o launch retorna um 403. Solução: feche as outras abas do Sakai, saia, entre novamente e reinicie o launch. Administradores também podem aumentar `sakai.csrf.token.cache.ttl` se isso acontecer em todo o cluster.
- **Incorporação em frame.** Confirme que `lti.frameheight` em `sakai.properties` é grande o suficiente (600 ou mais) para que o thread de comentários não seja cortado dentro de uma página de Lessons.

#### Schoology

O Schoology Enterprise tem dois cenários de instalação. Confirme qual se aplica antes de adicionar a ferramenta a um curso.

**1. Dois cenários de instalação**

- **(a) Instalação no nível Enterprise.** O Administrador do Sistema do Schoology instalou o FastComments no nível da organização e o atribuiu a todos os cursos ou a templates de curso específicos. Os instrutores pulam a instalação e vão direto para "Add Materials".
- **(b) Auto-instalação pelo instrutor.** O instrutor instala a ferramenta em um único curso em **Course Options** > **External Tools** > **Install LTI Apps**. A auto-instalação exige que o Administrador do Sistema tenha aprovado previamente o app FastComments no nível da organização.

**2. Adicionar o FastComments como material do curso**

Dentro do curso:

1. Abra o curso e vá para **Materials**.
2. Clique em **Add Materials** > **Add File/Link/External Tool**.
3. Escolha **External Tool**.
4. Selecione **FastComments** na lista de ferramentas registradas.
5. Defina um **Name** (é isso que os alunos veem na lista de materiais) e uma **Description** opcional.
6. Deixe **Enable Grading** (passback de notas) **DESLIGADO**. O FastComments não reporta notas de volta ao Schoology, então habilitar o passback de notas cria uma coluna vazia no diário de notas.
7. Clique em **Submit**.

O material agora aparece na lista de materiais do curso e abre o thread do FastComments quando clicado.

**3. Incorporação inline via editor de Rich Text**

Se o Administrador do Sistema habilitou o posicionamento de Deep Linking para o FastComments durante o registro, os instrutores podem incorporar o thread de comentários dentro de qualquer campo de Rich Text (instruções de tarefas, corpos de páginas, prompts de discussão):

1. Abra o editor de Rich Text na página desejada.
2. Clique no ícone **External Tool** (peça de quebra-cabeça) na barra de ferramentas.
3. Escolha **FastComments**.
4. No seletor de estilo de comentários do FastComments, mantenha **Comments** ou escolha um estilo Collab Chat e cole uma leitura, depois clique em **Add**. Consulte [Estilos de Comentários](#lti-commenting-styles).
5. Salve a página.

Se o botão External Tool não aparecer no editor de Rich Text, o Deep Linking está desabilitado para esta ferramenta neste tenant. Consulte as armadilhas abaixo.

**4. Visibilidade e atribuições por seção**

O Schoology define a disponibilidade da ferramenta por seção através de Course Options:

1. No curso, clique em **Course Options** > **External Tools**.
2. Para cada app LTI instalado, você controla se ele está disponível para todas as seções do curso ou para seções específicas.
3. Para restringir o FastComments a determinadas seções, desmarque as seções que não devem ver a ferramenta.
4. O acesso no nível da seção também controla quais seções veem a entrada **Add Materials** > **External Tool** para o FastComments.

**5. O que os alunos veem**

Os alunos clicam no material do FastComments (ou rolam até a incorporação inline) e chegam à discussão em thread. O SSO é automático via launch LTI do Schoology sob a conta do Schoology deles.

Mapeamento de papéis:

- `Administrator` do Schoology -> admin do FastComments
- `Instructor` do Schoology -> moderador do FastComments
- `Student` do Schoology -> comentarista do FastComments

**6. Armadilhas do Schoology**

- **Somente Enterprise.** Contas pessoais e gratuitas do Schoology não podem instalar ferramentas LTI 1.3. Se seu tenant está no plano gratuito, a opção **External Tools** está ausente em Course Options. Faça upgrade para o Schoology Enterprise para usar o FastComments.
- **Deep Linking desabilitado por padrão do tenant.** Alguns tenants do Schoology restringem o posicionamento de Deep Linking no nível da organização. Quando esse é o caso, os instrutores veem apenas o fluxo **Add Materials** > **External Tool** e não o botão External Tool no editor de Rich Text. Para habilitar a incorporação inline, o Administrador do Sistema vai para **System Settings** > **Integration** > **LTI 1.3** > **FastComments** e habilita o posicionamento **Content Item / Deep Linking**, depois salva.
- **Substituição de atribuição por seção.** Se o FastComments está atribuído no nível enterprise, mas o instrutor não consegue vê-lo em **Add Materials**, a seção do curso está excluída da atribuição no nível da organização. Peça ao Administrador do Sistema para adicionar a seção à atribuição do app FastComments.
- **Nome do material vs. identidade do thread.** Renomear o material no Schoology não move o thread de comentários. Os threads são indexados pelo ID do resource link LTI, então uma renomeação mantém o mesmo thread; excluir e recriar o material cria um thread novo e vazio.