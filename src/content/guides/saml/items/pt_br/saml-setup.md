Configurar a autenticação SAML no FastComments requer tanto a configuração no seu painel de administração quanto a configuração no seu provedor de identidade.

### Pré-requisitos

Antes de configurar o SAML, certifique-se de ter:

- O plano Unlimited do FastComments ou um plano empresarial personalizado. Os planos Creators, Flex e Pro não incluem SAML, exceto algumas contas antigas Flex e Pro que já o possuem.
- Acesso administrativo à sua conta FastComments
- Acesso administrativo ao seu provedor de identidade
- Os metadados SAML ou as informações de certificado do seu IdP

### Acessando a Configuração SAML

1. Faça login no seu [painel de administração do FastComments](https://fastcomments.com/auth/my-account)
2. Navegue até **API/SSO Settings** na barra lateral esquerda
3. Clique no botão **SAML Config**

Se você não vir o botão SAML Config, verifique se:
- O pacote da sua conta inclui SAML (Unlimited ou um plano empresarial personalizado)
- Você tem permissões administrativas
- Seu usuário possui as funções API Admin ou Admin Admin

### Configuração Básica do SAML

#### Ativar a Autenticação SAML

1. Marque a caixa de seleção **Enable SAML Authentication**
2. Isso ativa o SAML para o seu tenant e disponibiliza os campos de configuração

#### Campos Obrigatórios

**IdP Single Sign-On URL** *(Obrigatório)*
- A URL para onde os usuários serão redirecionados para autenticação
- Geralmente fornecida pelo seu provedor de identidade
- Exemplo: `https://your-company.okta.com/app/fastcomments/sso/saml`

**IdP X.509 Certificate** *(Obrigatório)*
- O certificado público do seu provedor de identidade
- Usado para verificar a autenticidade das respostas SAML
- Deve incluir o certificado completo com os marcadores BEGIN/END
- Exemplo de formato:
```
-----BEGIN CERTIFICATE-----
MIICXjCCAcegAwIBAgIBADANBgkqhkiG9w0BAQsFADA...
-----END CERTIFICATE-----
```

#### Campos Opcionais

**IdP Entity ID / Issuer**
- Identifica o seu provedor de identidade
- Se deixado em branco, o padrão é a sua URL do FastComments
- Deve corresponder ao emissor configurado no seu IdP

### Configuração Avançada

#### Configurações de Segurança

**Signature Algorithm**
- O padrão é SHA-256 (recomendado)
- Opções: SHA-1, SHA-256, SHA-512
- Deve corresponder à configuração do seu IdP

**Digest Algorithm**
- O padrão é SHA-256 (recomendado)
- Usado para o cálculo do digest nas respostas SAML
- Deve corresponder à configuração do seu IdP

**Name ID Format**
- O padrão é o formato Email Address
- Determina como os identificadores de usuário são formatados
- Opções comuns: Email Address, Persistent, Transient

#### Criptografia (Opcional)

**Private Key for Decryption**
- Necessária apenas se o seu IdP criptografar as asserções SAML
- Cole a sua chave privada usada para descriptografia
- A maioria das implantações não exige criptografia de asserções

### Salvando a Configuração

1. Revise todas as configurações para garantir a precisão
2. Clique em **Save SAML Configuration**
3. O sistema validará a sua configuração
4. Se for bem-sucedido, você verá uma mensagem de confirmação

### Próximos Passos

Depois de salvar a sua configuração SAML do FastComments:

1. Configure o seu provedor de identidade usando as informações do Service Provider
2. Teste o fluxo de autenticação
3. Configure as funções e permissões dos usuários conforme necessário

As informações do Service Provider necessárias para a configuração do seu IdP serão exibidas assim que o SAML estiver ativado.