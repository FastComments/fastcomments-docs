A integração LTI 1.3 do FastComments segue o princípio do menor privilégio: usa apenas as claims de launch necessárias para identificar o usuário, vincular comentários ao curso e recurso corretos e aplicar permissões baseadas em papéis.

O restante desta página mapeia cada claim consumida pela integração, cada serviço LTI Advantage que ela não solicita e cada categoria de dados que não coleta. Revisores de segurança e compras podem extrair as respostas diretamente das tabelas abaixo.

## Elementos de Dados Recebidos do LMS

Cada launch LTI 1.3 carrega um JWT assinado do LMS. O FastComments extrai as seguintes claims desse JWT e não usa nada além disso:

| Campo | Claim LTI | Finalidade | Obrigatório | Armazenado |
|-------|-----------|---------|----------|--------|
| Identificador do usuário | `sub` | Identifica o usuário de forma consistente entre os launches para que a mesma pessoa corresponda ao mesmo usuário SSO do FastComments | Sim | Sim, como parte de um ID SSO interno estável |
| Nome de exibição | `name` | Atribuição exibida ao lado dos comentários do usuário | Sim (usa "LMS User" como fallback se ausente) | Sim |
| E-mail | `email` | Correspondência de contas, notificações, moderação, correspondência de suporte | Opcional (a integração funciona sem ele) | Sim quando fornecido |
| URL do avatar | `picture` | Exibido nos comentários do usuário | Opcional | Apenas a URL; o FastComments não baixa nem rehospeda a imagem |
| Papéis | `https://purl.imsglobal.org/spec/lti/claim/roles` | Determina se o usuário é administrador, instrutor (moderador) ou estudante | Sim | Flags derivadas `isAdmin` / `isModerator` na sessão SSO |
| Contexto do curso | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Associa o tópico de comentários ao curso correto do LMS | Sim | Sim, como parte do identificador de página resolvido |
| Link de recurso | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Associa os comentários à atividade ou posicionamento de ferramenta correto dentro do curso | Sim quando presente | Sim, como parte do identificador de página resolvido |
| Deployment ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Direciona o launch para a configuração de tenant correta do FastComments | Sim | Sim, no registro de configuração LTI do FastComments |

## Claims e Scopes Declarados no Registro

Durante o Dynamic Registration do LTI 1.3, o FastComments se registra com `scope: ""` (sem scopes OAuth adicionais) e declara apenas estas claims OpenID Connect:

`iss`, `sub`, `name`, `email`, `picture`

Ele registra dois tipos de mensagem:

- `LtiResourceLinkRequest` - o launch padrão de curso para o FastComments.
- `LtiDeepLinkingRequest` - permite que instrutores posicionem a ferramenta FastComments dentro de um curso.

Nenhum token de acesso adicional é solicitado ao LMS.

## Serviços LTI Advantage Não Solicitados

| Serviço / scope | Solicitado? | Motivo |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | Não | A integração não precisa da lista de participantes do curso; a identidade do usuário chega em cada launch |
| Assignment and Grade Services (AGS) - scopes lineitem, score, result | Não | A integração não é compatível com diário de notas |
| Deep Linking além do retorno padrão de posicionamento | Nenhum dado adicional | O deep linking é usado apenas para o posicionamento da ferramenta pelo instrutor; nenhum conteúdo do curso é enumerado. Para os estilos Collab Chat, o FastComments armazena o título e o texto que o instrutor cola em seu próprio seletor, não nada lido do LMS |

## Dados Não Coletados

Além do próprio LTI, o FastComments não solicita nem recebe o seguinte do LMS ou do usuário:

| Categoria | Coletado? |
|----------|------------|
| Notas de estudantes | Não |
| Submissões de tarefas | Não |
| Registros de presença | Não |
| Listas completas de participantes do curso | Não |
| Identificadores governamentais | Não |
| Data de nascimento | Não |
| Endereço postal ou número de telefone | Não |
| Informações financeiras | Não |
| Credenciais de administrador do LMS | Não |

## Limites de Acesso

- O FastComments só recebe dados dentro de um launch LTI 1.3 autorizado e assinado pelas chaves registradas do LMS. A integração não chama o LMS de volta para obter informações adicionais.
- Os tokens de launch são de uso único e de vida curta. Tokens repetidos ou expirados são rejeitados.
- Os administradores do LMS controlam onde a ferramenta é implantada dentro de sua plataforma. O D2L Brightspace, por exemplo, suporta escopo por org-unit por deployment e configurações de segurança por deployment, o que permite aos administradores restringir a ferramenta a cursos ou org units específicos em vez de torná-la globalmente disponível. Moodle, Blackboard, Sakai e Schoology oferecem controles equivalentes por deployment em suas implementações LTI 1.3.

## Armazenamento e Retenção

O FastComments retém os dados derivados do LTI pela duração do serviço de comentários ativo e de acordo com as configurações de retenção definidas pelo cliente. Os dados de comentários são armazenados em armazenamento de produção criptografado em repouso. Em caso de encerramento da conta ou solicitação de exclusão por escrito, o FastComments exclui ou anonimiza os dados do cliente conforme o acordo aplicável.

Para detalhes completos sobre armazenamento e tratamento de dados, consulte a <a href="https://fastcomments.com/privacy-policy" target="_blank">Política de Privacidade do FastComments</a>.

## Cadência de Revisão

Qualquer novo recurso LTI que exija claims, scopes ou serviços LTI Advantage adicionais é revisado antes do lançamento para confirmar que o acesso solicitado é necessário e proporcional ao recurso sendo entregue.

## Declaração Curta para Questionários de Segurança

> O FastComments aplica o menor privilégio e a minimização de dados à sua integração LTI 1.3. A integração usa apenas as claims de launch LTI necessárias para autenticar o usuário (`sub`, `name`, `email`, `picture`), determinar seu papel e identificar o curso e o recurso aos quais os comentários pertencem. O FastComments não solicita Names and Role Provisioning Services, Assignment and Grade Services, dados de diário de notas, presença, listas completas de participantes ou acesso administrativo ao LMS. Os administradores do LMS mantêm o controle sobre em quais org units, cursos e deployments a ferramenta está disponível.