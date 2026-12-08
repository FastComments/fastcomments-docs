Com o SSO, ou single sign-on, os usuários que estão logados no seu site Joomla comentam com a conta deles do Joomla. Não há contas separadas para criar e nem sincronização de usuários para executar. As configurações ficam na aba **Single Sign-On** do plugin.

<div class="screenshot white-bg">
    <div class="title">Configurações de Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Configurações de Single Sign-On" />
</div>

## Modos de SSO

### None

O padrão. Os visitantes comentam como convidados ou com uma conta FastComments.

### Secure

Assina a identidade de cada usuário com o seu API Secret usando [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), para que o FastComments possa verificá-la. Este é o único modo que impede um visitante de postar como outro usuário, e é o modo recomendado assim que o API Secret for definido. Até que um API Secret seja inserido, o Secure funciona como None, então o widget nunca pede para usuários logados fazerem login novamente.

### Simple

Passa o nome, e-mail e avatar do usuário para o FastComments sem assinatura. Não é necessário um API Secret.

## Outras configurações

| Configuração | Descrição |
|---|---|
| **Commenter Name** | Mostrar o **Name** ou o **Username** do Joomla nos comentários. |
| **Gravatar Avatars** | Usar o Gravatar de cada usuário como avatar dele. A URL do Gravatar contém um hash do endereço de e-mail do usuário. |

Os Super Users do Joomla são passados para o FastComments como administradores, para que possam moderar a partir do widget de comentários. Os links de login e logout do widget levam à página de login do Joomla e à tarefa de logout, e retornam o usuário ao artigo.

<sup>(Opcional)</sup> Adicione seus administradores em [Users & Administrators](https://fastcomments.com/auth/my-account/users) e os moderadores em [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) para habilitar o rastreamento de estatísticas para eles.

## Alterando os dados do usuário

Antes de os dados do usuário serem assinados, o plugin dispara o evento `onFastCommentsUserData`. Um plugin pode alterar os dados, por exemplo para adicionar um `displayLabel` ou definir `isModerator` para um grupo de usuários. Os argumentos do evento são `subject` (o usuário do Joomla), `userData` e `mode` (`secure` ou `simple`). O [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) tem um exemplo de plugin.

Para saber como o SSO funciona em geral, veja a [seção de SSO](/guide-customizations-and-configuration.html#sso) da documentação de customização.