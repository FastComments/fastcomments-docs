Este guia aborda como adicionar o FastComments a um curso do Moodle 4.x depois que um administrador do site registrou a ferramenta e a configurou para aparecer no seletor de atividades. Se o FastComments ainda não estiver registrado, consulte primeiro o guia de registro do Moodle.

#### Abra o Curso em Modo de Edição

1. Entre no Moodle como um Professor Editor (ou função superior) do curso.
2. Abra o curso.
3. Ative o **Modo de edição** usando a chave no canto superior direito do cabeçalho do curso.

O Moodle 4.x substituiu o antigo dropdown "Adicionar uma atividade ou recurso" usado no 3.x por um diálogo de seletor de atividades em tela cheia. O Moodle 4.5 mantém o mesmo seletor, mas adiciona uma linha de itens favoritos (com estrela) no topo, então fixar o FastComments uma vez torna mais rápido acessá-lo nas seções seguintes.

#### Adicione a Atividade FastComments

1. Role até a seção do curso (tópico ou semana) onde a discussão pertence.
2. Clique em **Adicionar uma atividade ou recurso** na parte inferior dessa seção.
3. No diálogo do seletor, selecione **FastComments**. Se não o vir, vá para a seção de pegadinhas abaixo.

O formulário de configurações da atividade é aberto. Os campos que importam:

- **Nome da atividade** (obrigatório). Exibido na página do curso e no livro de notas. Exemplo: `Week 3 Discussion`.
- **Descrição da atividade**. Texto introdutório opcional renderizado acima do tópico de comentários.
- **Mostrar descrição na página do curso**. Marque isto se quiser que a descrição fique visível sem precisar clicar na atividade.
- **Ferramenta pré-configurada**. Defina como `FastComments` (selecionada automaticamente quando iniciada pelo seletor). Não altere.
- **Contêiner de inicialização**. Defina como **Nova janela**. Veja a seção de pegadinhas para saber por que "Mesma janela" quebra em algumas implantações do Moodle.
- **URL da ferramenta**, **Chave pública**, **Segredo compartilhado**, **Parâmetros personalizados**. Deixe em branco. O Registro Dinâmico tratou disso no nível do site.

Role até o final e clique em **Salvar e voltar ao curso** (ou **Salvar e exibir** para abrir a atividade imediatamente).

A atividade aparece como uma linha na seção com o ícone do FastComments. Os alunos clicam na linha para abrir o tópico de comentários.

#### Incorpore o FastComments Inline com o Editor

Para um tópico dentro de uma Página, capítulo de Livro, Lição ou qualquer outro recurso que use o editor Atto ou TinyMCE:

1. Abra o recurso em modo de edição.
2. Posicione o cursor onde o tópico deve aparecer.
3. Na barra de ferramentas do editor, clique no botão **LTI** / **Ferramenta externa**. No Atto, ele é rotulado como "Inserir conteúdo LTI Advantage". No TinyMCE (padrão no Moodle 4.3+), ele fica no menu **Mais** como **Ferramentas externas**.
4. Escolha **FastComments** na lista de ferramentas.
5. O FastComments pede um estilo de comentário. Mantenha **Comments** para um tópico de comentários, ou escolha **Collab Chat** (ou **Collab Chat + Comments**) e cole uma leitura para os alunos destacarem e discutirem inline. Clique em **Add**. Veja [Estilos de Comentário](#lti-commenting-styles).
6. O editor insere um bloco de espaço reservado LTI. Salve o recurso.

Cada instância incorporada é um tópico distinto, identificado pelo ID do item de conteúdo do deep-link, então uma Página com três incorporações do FastComments terá três tópicos independentes.

#### Restringir Acesso e Configurações de Grupo

As configurações padrão de atividades do Moodle se aplicam às atividades do FastComments:

- **Configurações comuns do módulo** > **Modo de grupo**. Definir isto como **Grupos separados** ou **Grupos visíveis** não divide o FastComments em tópicos por grupo por si só. O modo de grupo do Moodle apenas filtra o livro de notas e a lista de membros. Para executar um tópico separado por grupo, adicione uma atividade FastComments por grupo e use **Restringir acesso** para delimitar cada uma.
- **Restringir acesso** > **Adicionar restrição**. Suporta as condições padrão do Moodle: **Data**, **Nota**, **Grupo**, **Agrupamento**, **Perfil do usuário** e conjuntos de restrições aninhados. Use **Grupo** para bloquear uma atividade FastComments a um único grupo.
- **Conclusão de atividade**. Defina como **Os alunos devem visualizar esta atividade para concluí-la** se quiser rastreamento de conclusão. O FastComments atualmente não reporta um evento de conclusão de volta ao Moodle além da inicialização.

#### Mapeamento de Papéis

O FastComments lê a claim `roles` do LTI que o Moodle envia em cada inicialização e a mapeia da seguinte forma:

- Moodle **Manager** ou **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** ou **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> somente leitura

Administradores podem excluir qualquer comentário, banir usuários e editar as configurações do tópico. Moderadores podem excluir e aprovar comentários dentro do tópico em que foram inicializados. Papéis personalizados do Moodle herdam o mapeamento do arquétipo do qual foram clonados.

#### O Que os Alunos Veem

Os alunos clicam na atividade FastComments (ou rolam até o bloco incorporado dentro de uma Página ou Livro). O Moodle envia a identidade deles ao FastComments via inicialização LTI:

- Sem tela de login. O FastComments os autentica usando a conta do Moodle.
- O nome de exibição, e-mail e avatar deles vêm do Moodle.
- O tópico é delimitado por `(Moodle site, course, resource link ID)`, então a mesma atividade duplicada em outro curso recebe um tópico novo.
- Respostas encadeadas, votação e notificações funcionam da mesma forma que em um tópico FastComments autônomo.

#### Bloqueie o Acesso Público (Recomendado)

Por padrão, os dados de comentários do FastComments são publicamente legíveis. Qualquer pessoa que consiga adivinhar a URL de um tópico ou um endpoint da API pode ver seus comentários, mesmo fora do Moodle. Para discussões de curso, você quase certamente vai querer restringir a visualização apenas aos alunos matriculados.

Abra sua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalização do widget</a> e crie uma regra com **Require SSO To View Comments** ativado, depois defina o nível de segurança como **Secure SSO** para que os tópicos só possam ser carregados através da inicialização LTI assinada.

Veja [Protegendo Tópicos de Comentários com Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para o passo a passo completo, incluindo como delimitar a regra a um único domínio ou página.

#### Pegadinhas do Moodle

**FastComments ausente no seletor de atividades.** O administrador do site registrou a ferramenta, mas não definiu **Tool configuration usage** como **Show in activity chooser and as a preconfigured tool**. Corrija isto em **Administração do site** > **Plugins** > **Módulos de atividade** > **Ferramenta externa** > **Gerenciar ferramentas** > ícone de engrenagem no bloco do FastComments.

**A inicialização falha ou mostra um quadro em branco quando definida como "Mesma janela".** Os cookies de sessão do Moodle usam `SameSite=Lax` por padrão, e alguns navegadores os removem no POST cross-site que o LTI 1.3 usa para retornar do FastComments. Defina o **Contêiner de inicialização** como **Nova janela** na atividade. Isto é um requisito rígido para o FastComments incorporado dentro de uma Página ou Livro, já que o caminho de inicialização incorporado pelo editor sempre abre uma nova janela.

**A claim `iss` é a URL do site Moodle, não um ID de tenant.** O FastComments usa a URL do site Moodle (o valor de configuração `wwwroot`) como o emissor LTI. Se sua instância do Moodle mudar para um novo domínio ou você alterar o `wwwroot`, os tópicos FastComments existentes permanecem vinculados ao emissor antigo e não corresponderão a novas inicializações. Registre a ferramenta novamente contra a nova URL e migre os tópicos pelo admin do FastComments, se necessário.

**Backup e restauração de atividades.** Fazer backup de um curso e restaurá-lo em um novo curso cria novos IDs de link de recurso, então as atividades FastComments restauradas começam com tópicos vazios. O curso original mantém os tópicos originais. Este é o comportamento esperado, não um bug.

**TinyMCE padrão no Moodle 4.5.** O Moodle 4.5 vem com o TinyMCE como editor padrão para novas instalações. O botão de Ferramenta externa fica no menu **Mais** (`...`) em vez da barra de ferramentas principal. Sites mais antigos que foram atualizados do 4.1 mantêm o Atto, a menos que um administrador tenha alterado o padrão.