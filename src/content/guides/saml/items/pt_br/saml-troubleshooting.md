Este guia aborda problemas comuns de autenticação SAML e suas soluções.

### Problemas de Certificado e Segurança

#### Erro de Certificado Inválido

**Sintomas**:
- Erro "Certificate validation failed" (falha na validação do certificado)
- Usuários não conseguem concluir a autenticação SAML
- Respostas SAML são rejeitadas

**Causas Comuns**:
- O formato do certificado está incorreto
- O certificado expirou
- Foi fornecido o certificado errado
- Caracteres extras ou espaços em branco no certificado

**Soluções**:
1. **Verifique o Formato do Certificado**:
   - Certifique-se de que o certificado inclui os marcadores `-----BEGIN CERTIFICATE-----` e `-----END CERTIFICATE-----`
   - Remova quaisquer espaços em branco ou quebras de linha extras
   - Copie o certificado diretamente dos metadados ou da configuração do IdP

2. **Verifique a Validade do Certificado**:
   - Verifique se o certificado não expirou
   - Confirme se o certificado é do IdP correto
   - Use validadores de certificado online para verificar o formato

3. **Baixe o Certificado Novamente**:
   - Baixe um certificado novo do IdP
   - Use a URL de metadados do IdP, se disponível
   - Confirme se o certificado corresponde à configuração atual do IdP

#### Falha na Verificação de Assinatura

**Sintomas**:
- Erros de validação da assinatura da asserção SAML
- A autenticação falha após o login no IdP
- Mensagens de erro "Invalid signature" (assinatura inválida)

**Soluções**:
1. **Incompatibilidade de Algoritmo**:
   - Verifique se o algoritmo de assinatura no FastComments corresponde ao do IdP
   - Tente diferentes algoritmos de assinatura (SHA-256, SHA-1, SHA-512)
   - Verifique se o algoritmo de digest corresponde à configuração do IdP

2. **Problemas de Certificado**:
   - Certifique-se de que o certificado de assinatura correto está configurado
   - Verifique se o certificado corresponde à chave privada usada pelo IdP
   - Verifique se há rotação de certificado no IdP

### Problemas de Configuração

#### Entity ID ou ACS URL Incorretos

**Sintomas**:
- O IdP reporta "Unknown Service Provider" (provedor de serviço desconhecido)
- As respostas SAML vão para o endpoint errado
- A autenticação não é concluída

**Soluções**:
1. **Verifique as Informações do SP**:
   - Copie o Entity ID exato da configuração do FastComments
   - Certifique-se de que a ACS URL corresponde ao formato: `https://fastcomments.com/saml/callback/{tenant-id}`
   - Verifique se há erros de digitação no tenant ID

2. **Configuração do IdP**:
   - Atualize o IdP com o SP Entity ID correto
   - Configure a ACS/Reply URL adequada
   - Verifique as configurações de binding do IdP (HTTP-POST é preferível)

#### Atributos Ausentes ou Incorretos

**Sintomas**:
- Usuários criados sem as funções adequadas
- Informações do perfil do usuário ausentes
- Erros "Email required" (e-mail obrigatório)

**Soluções**:
1. **Atributo de E-mail**:
   - Certifique-se de que o IdP envia o atributo de e-mail
   - Verifique o mapeamento do nome do atributo (email, emailAddress, etc.)
   - Verifique se o valor do e-mail é um endereço de e-mail válido

2. **Atributos de Função**:
   - Confirme se o IdP envia informações de função/grupo
   - Verifique se os nomes dos atributos de função correspondem às expectativas do FastComments
   - Verifique se os valores das funções correspondem exatamente aos nomes de funções do FastComments

3. **Formato do Atributo**:
   - Teste os formatos de função em array e separados por vírgula
   - Certifique-se de que os valores dos atributos não tenham espaços em branco extras
   - Verifique a sensibilidade a maiúsculas e minúsculas nos nomes das funções

### Problemas no Fluxo de Autenticação

#### Loop de Redirecionamento

**Sintomas**:
- O navegador redireciona infinitamente entre o FastComments e o IdP
- A autenticação nunca é concluída
- Múltiplos redirecionamentos exibidos nas ferramentas de desenvolvedor do navegador

**Soluções**:
1. **Verifique a Configuração do SP**:
   - Verifique se o Entity ID corresponde exatamente à configuração do IdP
   - Certifique-se de que a ACS URL está corretamente configurada no IdP
   - Verifique se há barras finais nas URLs

2. **Problemas de Sessão**:
   - Limpe os cookies do navegador e tente novamente
   - Teste em uma janela anônima/privada do navegador
   - Verifique as configurações de tempo limite de sessão

#### Acesso Negado Após a Autenticação

**Sintomas**:
- A autenticação SAML é bem-sucedida
- O usuário é redirecionado para o FastComments
- Mensagem "Access denied" (acesso negado) ou erro de permissões exibida

**Soluções**:
1. **Atribuição de Funções**:
   - Verifique se o usuário possui as funções adequadas no IdP
   - Verifique se o atributo de função está sendo enviado na resposta SAML
   - Confirme se os nomes das funções correspondem exatamente aos requisitos do FastComments

2. **Limitações do Pacote**:
   - Verifique se a conta possui o plano Unlimited ou um plano empresarial personalizado
   - Verifique se o recurso SAML está habilitado para o pacote
   - Entre em contato com o suporte se o pacote incluir SAML, mas o recurso estiver indisponível

### Problemas Específicos do Provedor de Identidade

#### Microsoft Azure AD

**Problemas Comuns**:
- Atribuições de funções do aplicativo não refletidas nos tokens
- Claims não sendo enviados corretamente
- Requisitos de atribuição de usuário

**Soluções**:
- Verifique a atribuição do usuário ao aplicativo FastComments
- Verifique se as funções do aplicativo estão configuradas corretamente
- Certifique-se de que o mapeamento de claims inclui os atributos necessários

#### Okta

**Problemas Comuns**:
- Filtros de grupo não funcionando corretamente
- Instruções de atributo mal configuradas
- Problemas de atribuição de aplicativo

**Soluções**:
- Revise a configuração das instruções de atributo
- Verifique as regras de atribuição e filtragem de grupos
- Verifique se o aplicativo está atribuído aos usuários/grupos apropriados

#### Google Workspace

**Problemas Comuns**:
- Atributos personalizados não mapeados corretamente
- Associação a grupos não sendo enviada
- Erros de configuração do aplicativo SAML

**Soluções**:
- Configure um esquema personalizado para os atributos de função
- Verifique a propagação da associação a grupos
- Verifique o mapeamento de atributos do aplicativo SAML

### Problemas de Rede e Conectividade

#### Erros de Tempo Limite

**Sintomas**:
- O processo de autenticação excede o tempo limite
- Erros "Request timeout" (tempo limite da requisição) ou similares
- Fluxo de autenticação lento

**Soluções**:
1. **Conectividade de Rede**:
   - Verifique se as regras do firewall permitem a comunicação com o FastComments
   - Verifique a resolução de DNS para fastcomments.com
   - Teste a conectividade de rede do IdP para o FastComments

2. **Problemas de Desempenho**:
   - Verifique os tempos de resposta do IdP
   - Verifique se a validação da cadeia de certificados não está lenta
   - Considere a latência de rede entre o IdP e os usuários

#### Problemas de SSL/TLS

**Sintomas**:
- Avisos de certificado durante a autenticação
- Falhas no handshake SSL
- Erros "Secure connection failed" (falha na conexão segura)

**Soluções**:
- Certifique-se de que todos os endpoints SAML usam HTTPS
- Verifique a validade dos certificados para todos os domínios envolvidos
- Verifique a compatibilidade da versão do TLS

### Depuração e Logs

#### Habilitando Informações de Depuração

1. **Ferramentas de Desenvolvedor do Navegador**:
   - Monitore a aba Network durante o fluxo SAML
   - Verifique o Console em busca de erros de JavaScript
   - Examine as requisições POST SAML (se visíveis)

2. **Logs do IdP**:
   - Habilite a depuração SAML no seu IdP
   - Revise os logs do IdP para obter detalhes de requisições/respostas SAML
   - Verifique se há problemas de mapeamento de atributos

#### Mensagens de Log Comuns

**Logs do FastComments**:
- "SAML config not found" - SAML não habilitado ou mal configurado
- "Invalid certificate" - Falha na validação do certificado
- "Missing email attribute" - E-mail obrigatório não fornecido na resposta SAML

**Logs do IdP**:
- "Unknown service provider" - Incompatibilidade de Entity ID
- "Invalid ACS URL" - URL do Assertion Consumer Service incorreta
- "User not assigned" - Usuário sem acesso ao aplicativo SAML

### Obtendo Ajuda

#### Informações a Reunir

Ao entrar em contato com o suporte, forneça:
- Mensagens de erro exatas e carimbos de data/hora
- Detalhes da configuração SAML (sem dados sensíveis)
- Tipo e versão do IdP
- Passos para reproduzir o problema
- Informações do navegador e da rede

#### Suporte do FastComments

Para problemas relacionados ao SAML:
1. Use o [portal de suporte](https://fastcomments.com/auth/my-account/help)
2. Inclua o tenant ID e os e-mails dos usuários afetados
3. Forneça mensagens de erro e detalhes da configuração
4. Especifique o tipo de IdP e a abordagem de configuração

#### Suporte do IdP

Para problemas específicos do IdP:
- Consulte a documentação do IdP para solução de problemas de SAML
- Use os canais de suporte do IdP para problemas de configuração
- Utilize os fóruns da comunidade do IdP para problemas comuns

### Dicas de Prevenção

#### Melhores Práticas

1. **Teste Cuidadosamente**:
   - Teste as alterações de configuração em um ambiente de não produção
   - Verifique com vários usuários de teste
   - Documente as configurações que funcionam

2. **Monitore Regularmente**:
   - Configure o monitoramento de falhas de autenticação SAML
   - Revise as datas de expiração dos certificados
   - Monitore alterações na configuração do IdP

3. **Documentação**:
   - Mantenha a documentação da configuração SAML
   - Documente quaisquer configurações personalizadas ou soluções alternativas
   - Mantenha as informações de contato dos administradores do IdP

#### Manutenção Proativa

1. **Gerenciamento de Certificados**:
   - Monitore as datas de expiração dos certificados
   - Planeje procedimentos de rotação de certificados
   - Teste as atualizações de certificado antes da expiração

2. **Revisões de Configuração**:
   - Revise regularmente a configuração SAML
   - Verifique se a configuração do IdP permanece atualizada
   - Atualize a documentação conforme as alterações são feitas