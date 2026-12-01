Um objeto `DomainConfig` representa a configuração de um domínio para um tenant.

A estrutura do objeto `DomainConfig` é a seguinte:

[inline-code-attrs-start title = 'Estrutura do Domain Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Um domínio, não uma URL, como "fastcomments.com" ou "www.example.com". O subdomínio pode ser incluído se desejar limitar a um subdomínio. Máximo de 1000 caracteres. **/
    domain: string
    /** O From-Name usado ao enviar e-mails. **/
    emailFromName?: string
    /** O From-Email usado ao enviar e-mails. Certifique-se de que o SPF está configurado para permitir que mail.fastcomments.com envie e-mails como o domínio usado neste atributo. **/
    emailFromEmail?: string
    /** READONLY. Quando o objeto foi criado. **/
    createdAt: string
    /** O logotipo relacionado a este domínio. Usado em e-mails. Use HTTPS. **/
    logoSrc?: string
    /** Um logotipo menor relacionado a este domínio. Use HTTPS. **/
    logoSrc100px?: string
    /** A URL de cancelamento de inscrição usada no rodapé de cada e-mail enviado. Deve ser https, em um dos seus domínios configurados ou em um subdomínio de um deles. Suporta uma variável "[userId]". Usuários SSO são vinculados diretamente a ela. Outros usuários são descadastrados pelo FastComments primeiro e, em seguida, redirecionados para ela. Veja "Para Personalização de E-mail" abaixo. **/
    footerUnsubscribeURL?: string
    /** Os cabeçalhos usados em cada e-mail enviado. Útil, por exemplo, para definir cabeçalhos relacionados a cancelamento de inscrição para melhorar a entrega. Uma entrada List-Unsubscribe suporta uma variável "[userId]" e é usada apenas para usuários SSO. **/
    emailHeaders?: Record<string, string>
    /** Desativa todos os links de cancelamento de inscrição. Não recomendado, pode prejudicar as taxas de entrega. **/
    disableUnsubscribeLinks?: boolean
    /** Configuração DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura do DKIM Config'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** O nome de domínio no seu registro DKIM. **/
    domainName: string
    /** O seletor de chave DKIM a ser usado. **/
    keySelector: string
    /** A chave pública, em formato PEM. Retornada nas respostas GET. **/
    publicKey: string
    /** @deprecated Não é mais retornada nas respostas da API. Aceita na escrita para compatibilidade retroativa. **/
    privateKey?: string
}
[inline-code-end]

### Para Autenticação

A Configuração de Domínio é usada para determinar quais sites podem hospedar o widget do FastComments para a sua conta. Esta é uma forma básica
de autenticação, o que significa que adicionar ou remover qualquer Configuração de Domínio pode impactar a disponibilidade da sua instalação do FastComments
em produção.

Não remova ou atualize a propriedade `domain` de um `Domain Config` para um domínio que esteja atualmente em uso, a menos que a intenção seja desativar esse domínio.

Isso tem o mesmo comportamento que remover um domínio de [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Observe também que remover um domínio da interface `My Domains` removerá qualquer configuração correspondente para esse domínio que possa ter sido adicionada por meio dessa interface.

### Para Personalização de E-mail

O link de cancelamento de inscrição no rodapé do e-mail, e o recurso de cancelamento com um clique oferecido por muitos clientes de e-mail, podem ser configurados por meio desta API definindo `footerUnsubscribeURL` e `emailHeaders`, respectivamente.

`footerUnsubscribeURL` também pode ser definido sem a API, na página [My Domains](https://fastcomments.com/auth/my-account/configure-domains) em **Show Advanced Options**, na seção **Unsubscribe Page** de cada domínio.

`footerUnsubscribeURL` deve ser uma URL `https://` cujo host seja um dos seus domínios configurados, ou um subdomínio de um deles. Por exemplo, se `example.com` estiver configurado, `https://example.com/unsubscribed` e `https://www.example.com/unsubscribed` são ambos permitidos. Outras URLs são rejeitadas com o código de erro `footer-unsubscribe-url-invalid`.

O comportamento de `footerUnsubscribeURL` depende do usuário que recebe o e-mail:

- **Usuários SSO** são vinculados diretamente à sua URL, com `[userId]` substituído pelo id do usuário SSO deles. Seu site é responsável por cancelar a inscrição deles, por exemplo, definindo `optedInNotifications` como `false` no `SSOUser` via API.
- **Todos os outros usuários**, como comentaristas convidados, são vinculados primeiro ao FastComments, porque apenas o FastComments pode verificar a solicitação para eles. O FastComments os descadastra de todos os e-mails de notificação de comentários e, em seguida, os redireciona para a sua URL, para que você possa exibir a confirmação no seu próprio site. Não é necessário fazer login. Se o link tiver expirado, o FastComments exibe sua própria página de erro em vez de redirecionar.

O cancelamento de inscrição com um clique dos clientes de e-mail continua funcionando para todos os usuários. Usuários que não são SSO sempre recebem os cabeçalhos `List-Unsubscribe` e `List-Unsubscribe-Post` do FastComments, mesmo que `emailHeaders` defina os seus próprios, pois seu endpoint não tem como verificar as solicitações deles. Os clientes de e-mail enviam solicitações de um clique em segundo plano, então essas nunca são redirecionadas.

### Para DKIM

Após definir seus registros DNS de DKIM, basta atualizar o DomainConfig com sua configuração DKIM usando a estrutura definida.