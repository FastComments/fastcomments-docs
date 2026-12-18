Depois que um administrador registrar o FastComments como uma ferramenta LTI 1.3 Advantage e aprovar as políticas da instituição, os instrutores o adicionam aos cursos por meio dos pontos de posicionamento padrão do Blackboard. As etapas exatas diferem entre o Ultra Course View e o Original Course View, então ambos são abordados abaixo.

#### Ultra Course View

O Ultra Course View é o padrão no Blackboard Learn SaaS a partir de 2026.

1. Abra o curso e vá para a página **Course Content**.
2. Passe o mouse ou toque onde deseja que o tópico de comentários apareça no índice e clique no botão roxo **+** (Add content).
3. Escolha **Content Market**. O painel do Content Market lista todas as ferramentas LTI aprovadas e posicionamentos de Building Block para sua instituição.
4. Encontre o bloco **FastComments** e clique nele. O Blackboard cria um item de conteúdo na posição onde você abriu o menu **+**.
5. O item aparece no índice como uma entrada "Visible to students" por padrão para instrutores que têm **Hide from students** desativado como padrão pessoal. Se o seu padrão for **Hidden**, o item será criado oculto e você poderá alterar o seletor de visibilidade na linha do item quando estiver pronto.
6. Para renomear o item, clique no título no índice e digite um novo rótulo. O título que os alunos veem no índice é independente do identificador do tópico do FastComments, então renomear é seguro a qualquer momento.

Se você não vê **Content Market** como uma opção, sua instituição ocultou o posicionamento. Você também pode acessar o mesmo seletor por meio de **More tools** no mesmo menu **+**, no grupo **LTI Tools**.

#### Original Course View

O Original Course View ainda é suportado no Learn SaaS e continua sendo a experiência principal para sites auto-hospedados do Learn 9.1 na linha de lançamento do Q4 2024 CU.

1. Abra o curso e entre em uma **Content Area** (por exemplo, a área padrão **Information** ou **Content** no menu do curso).
2. Ative o **Edit Mode** com o interruptor no canto superior direito da página.
3. Clique em **Build Content** na barra de ações.
4. No submenu **Learning Tools**, clique em **FastComments**. O submenu Learning Tools é preenchido a partir dos posicionamentos de ferramentas LTI 1.3 depois que um administrador registra a ferramenta. Se você não o vê, consulte a seção de pegadinhas abaixo.
5. No formulário **Create FastComments**, defina:
   - **Name**: o rótulo que os alunos veem na área de conteúdo.
   - **Description**: texto opcional exibido acima do tópico incorporado.
   - **Permit Users to View this Content**: interruptor de disponibilidade Sim/Não.
   - **Track Number of Views**: ative se quiser as estatísticas de visualização por item do Blackboard. O FastComments executa suas próprias análises de forma independente.
   - **Date and Time Restrictions**: janelas opcionais de **Display After** / **Display Until**.
6. Envie. A ferramenta aparece como um item clicável na área de conteúdo.

#### Incorporando Dentro de um Item ou Documento

Em ambas as visualizações de curso, os instrutores incorporam o FastComments inline dentro do corpo de um Item, Document ou qualquer campo de rich-text por meio do botão LTI Advantage do Content Editor.

Ultra Course View:

1. Crie ou edite um **Document**.
2. Clique em **Add content** dentro do corpo do documento onde deseja que o tópico apareça.
3. Na barra de ferramentas do editor, abra o menu **Insert content** e clique em **Content Market** (o ponto de entrada LTI Advantage / Deep Linking).
4. Escolha **FastComments**. O FastComments pede um estilo de comentário: mantenha **Comments**, ou escolha **Collab Chat** (ou **Collab Chat + Comments**) e cole uma leitura. Clique em **Add**, e o Blackboard insere um bloco incorporado no corpo do documento na posição do cursor. Veja [Estilos de Comentário](#lti-commenting-styles).
5. Salve o documento. Os alunos veem o tópico renderizado inline conforme rolam a página.

Original Course View:

1. Edite qualquer item com um corpo de rich-text.
2. Na barra de ferramentas do Content Editor, clique no ícone de mais **Add Content** e escolha **Content Market** (rotulado como **Add Content from External Tool** em CUs mais antigos do Q4 2024).
3. Escolha **FastComments**, selecione um estilo de comentário e clique em **Add**. O editor insere um bloco de espaço reservado referenciando o recurso de deep link.
4. Envie o item.

Cada incorporação de deep link produz seu próprio tópico do FastComments, então um Item com dois blocos do FastComments incorporados tem dois fluxos de comentários independentes.

#### Visibilidade, Condições de Liberação e Restrições de Grupo

Os itens de conteúdo do FastComments se comportam como qualquer outro item de conteúdo do Blackboard para as regras de controle de acesso aplicadas sobre eles.

- Ultra: clique no seletor de visibilidade na linha (**Visible to students**, **Hidden from students**, **Conditional availability**). A disponibilidade condicional suporta janelas de data/hora, regras de desempenho contra itens do gradebook e regras de membros contra grupos do curso.
- Original: abra o menu de contexto do item e escolha **Adaptive Release** ou **Adaptive Release: Advanced** para restringir a ferramenta por data, associação, nota ou status de revisão. Use **Set Group Availability** no item para restringir a grupos específicos do curso.

O FastComments respeita o que o controle do Blackboard decidir. Se o Blackboard ocultar o item de um aluno, o lançamento LTI nunca acontece para esse aluno e ele não aparece na visualização de moderador.

#### Comportamento do Gradebook

O FastComments não reporta notas de volta por meio do LTI Advantage Assignment and Grade Services. Nenhuma coluna de nota é criada automaticamente para itens de conteúdo do FastComments.

Se o seu tenant do Blackboard estiver configurado para criar automaticamente uma coluna no gradebook para cada novo item de conteúdo, independentemente dos metadados de avaliação, uma coluna vazia aparecerá de qualquer forma. Para ocultá-la:

- Ultra: abra o **Gradebook**, clique no cabeçalho da coluna, escolha **Edit** e desative **Show to students** e **Include in calculations**. Ou use **Delete** se sua instituição permitir a exclusão de colunas para itens não avaliados.
- Original: abra o **Grade Center**, clique na seta da coluna, escolha **Hide from Users (on/off)** e, opcionalmente, **Hide from Instructor View** em **Column Organization**.

#### O Que os Alunos Veem

Quando um aluno abre o item do FastComments ou rola até um bloco incorporado:

1. O Blackboard lança a mensagem LTI 1.3 para o FastComments. O aluno está autenticado via SSO usando sua identidade do Blackboard (nome, e-mail, avatar, função) sem ver um formulário de login.
2. O tópico de comentários é renderizado no iframe. Threads, respostas, menções e reações estão todos disponíveis com base nas configurações do widget de comentários definidas no FastComments.
3. Seus comentários são atribuídos à sua conta do Blackboard. Se o aluno editar seu nome ou foto no Blackboard mais tarde, o próximo lançamento atualiza o perfil do FastComments.

Mapeamento de funções do Blackboard para o FastComments:

- **System Administrator** e **Course Builder** mapeiam para **admin** do FastComments.
- **Instructor** e **Teaching Assistant** mapeiam para **moderator** do FastComments.
- **Student**, **Guest** e **Observer** mapeiam para **commenter** do FastComments.

Os moderadores veem controles de moderação (fixar, ocultar, banir, excluir) inline em cada comentário do tópico.

#### Restringir o Acesso Público (Recomendado)

Por padrão, os dados de comentários do FastComments são publicamente legíveis. Qualquer pessoa que adivinhe a URL de um tópico ou endpoint da API pode ver seus comentários, mesmo fora do Blackboard. Para discussões de curso, você quase certamente deseja restringir a visualização apenas aos alunos matriculados.

Abra sua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalização do widget</a> e crie uma regra com **Require SSO To View Comments** ativado, depois defina o nível de segurança como **Secure SSO** para que os tópicos só possam ser carregados por meio do lançamento LTI assinado.

Veja [Protegendo Tópicos de Comentários com Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para o passo a passo completo, incluindo como limitar a regra a um único domínio ou página.

#### Escopo do Tópico

O FastComments define o escopo de cada tópico por **(host do Blackboard, ID do curso, ID do resource link)**. Dois itens do FastComments no mesmo curso produzem dois tópicos. O mesmo item copiado entre dois shells de curso (por exemplo, por meio de cópia de curso) produz dois tópicos, porque o Blackboard emite um novo resource link ID durante a cópia. Para manter um tópico compartilhado entre cópias de curso, use Deep Linking com um URN de tópico explícito configurado no FastComments antes de lançar a cópia.

#### Pegadinhas Específicas do Blackboard

**Bloco do FastComments ausente no menu Build Content (Original) ou no Content Market (Ultra).** O administrador aprovou a ferramenta, mas deixou uma política da instituição bloqueando o posicionamento relevante. Vá para **Administrator Panel** > **Integrations** > **LTI Tool Providers**, edite a entrada do FastComments e confirme que os posicionamentos **Course Content Tool** (Original) e **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra) estão ativados. Salve e atualize a página do curso.

**Erro "Tool not configured for this context" ou "Tool is not deployed" no lançamento.** O escopo de implantação registrado durante o registro dinâmico não corresponde ao contexto da instituição ao qual o curso pertence. Na entrada do provedor de ferramentas do Blackboard, verifique se o **Deployment ID** corresponde ao que o FastComments mostra em sua página de LTI 1.3 Configuration para este tenant. Se diferirem, exclua o posicionamento e execute novamente o registro dinâmico a partir de uma URL de registro nova (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">obtenha aqui</a>).

**A altura do iframe parece fixa ou o conteúdo é cortado.** Alguns tenants do Blackboard vêm com uma Content Security Policy estrita que bloqueia o postMessage padrão de redimensionamento de iframe do LTI. O FastComments emite tanto a mensagem no estilo Canvas `lti.frameResize` quanto a mensagem no formato da especificação IMS `org.imsglobal.lti.frameResize` para maximizar a compatibilidade, mas uma substituição de CSP no nível do tenant bloqueia o listener do pai. Peça ao seu administrador para confirmar que `*.fastcomments.com` está na allowlist de ferramentas LTI e que nenhum cabeçalho CSP personalizado está removendo eventos postMessage. O redimensionamento então funciona sem configuração adicional.

**A cópia de curso duplica tópicos.** A cópia de curso do Blackboard emite novos resource link IDs para posicionamentos LTI, então os cursos copiados começam com tópicos vazios. Isso é esperado. Se você precisar que o curso copiado herde o tópico original, configure o Deep Linking com um URN de tópico explícito antes de copiar, ou entre em contato com o suporte do FastComments para remapear IDs de tópicos em massa.

**O aluno vê um erro genérico do Blackboard no lançamento.** A causa é uma claim `email` ausente ou desatualizada. Confirme se a política da instituição para o FastComments tem **Role**, **Name** e **Email Address** ativados em **User Fields to Send**. Salve e lance novamente em uma sessão nova do navegador.