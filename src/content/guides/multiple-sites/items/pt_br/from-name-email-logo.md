Às vezes o FastComments precisa enviar e-mails aos seus usuários, especialmente se você não estiver usando SSO Seguro.

Exemplos disso incluem a verificação da conta ou atividade ao comentar pela primeira vez. O FastComments
também enviará notificações sobre respostas aos seus comentários.

Quando o FastComments envia e-mails aos seus usuários, usamos um Nome de Remetente (From Name) e E-mail padrão de `FastComments Robot` e `noreply@fastcomments.com`.

Também usamos nosso próprio logotipo no rodapé desses e-mails.

Se você possui o FastComments Flex, Pro ou Unlimited, tudo isso pode ser personalizado por domínio através da "Página Meus Domínios":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formulário de configurações de e-mail por domínio com os campos Nome de Remetente, E-mail de Remetente e upload de logotipo'; title='Personalizando Nome de Remetente, E-mail e Logotipo' app-screenshot-end]

Ao personalizar o logotipo exibido nos e-mails, certifique-se de que o tamanho que você está enviando é o mesmo tamanho que deseja exibir no rodapé do e-mail.

### Ao Personalizar o `From Domain`

Se você personalizar o `From Domain`, os provedores e clientes de e-mail precisam saber que o FastComments está autorizado a enviar e-mails em seu nome. Caso contrário,
definir o `From Domain` sem seguir os passos abaixo provavelmente resultará em e-mails indo para o spam.

#### 1. Configurar SPF

Para permitir que o FastComments envie e-mails com segurança como seu domínio, certifique-se de adicionar um registro SPF que nos permita fazer isso.

Certifique-se de que existem registros SPF para permitir que `mail.fastcomments.com` e `sib.fastcomments.com` enviem e-mails como seu domínio.

Mais informações sobre como fazer isso estão aqui: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Configurar DKIM

Além do SPF, você deve configurar o DKIM. Assim que sua configuração de DNS estiver pronta, você pode clicar em "Show Advanced" na página de configurações de domínio
para exibir as configurações de DKIM por domínio.

Você também pode [invocar a API](/guide-api.html#domain-config-structure) para definir a configuração de DKIM.

### Links de Descadastro

Ao usar SSO, os recursos de descadastro usados em e-mails e notificações podem ser personalizados [através da API DomainConfigs](/guide-api.html#domain-config-structure).

### Ofuscação de Links em E-mails

Se a reputação do domínio do seu site está fazendo com que os e-mails de notificação caiam no spam, você pode rotear os botões de "ver comentário" através do `fastcomments.com` em vez de vincular diretamente à sua página. Os provedores de caixa de correio avaliam cada link no corpo do e-mail em relação à reputação do destino, então quando seu domínio está sendo sinalizado, os links diretos contribuem para a pontuação de spam, independentemente de quão limpa seja sua configuração de envio.

Ative isso em "Show Advanced" na página Meus Domínios, na seção "Email Link Obfuscation". A configuração é por domínio.

Quando ativado, os links nos e-mails de menção, resposta, novo comentário, página de inscritos, comentário de perfil e digestão são reescritos como tokens curtos que redirecionam para a página original ao clicar. O destino é vinculado ao seu tenant: o redirecionamento só encaminha para URLs cujo host corresponde a um dos seus domínios configurados, e os tokens expiram automaticamente após 30 dias.

A experiência ao clicar permanece inalterada. Os leitores ainda chegam à sua página com o comentário visível na tela.