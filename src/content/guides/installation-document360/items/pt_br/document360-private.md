As configurações de acesso de leitor `Private` e `Mixed` do Document360 controlam quem pode abrir um artigo. Elas não controlam o acesso aos comentários, que são armazenados no FastComments. Por padrão, os dados de comentários no FastComments estão publicamente disponíveis.

O código neste guia não passa o leitor autenticado do Document360 para o FastComments. Os leitores de uma base de conhecimento privada comentam da mesma forma que os leitores de uma pública.

O FastComments pode autenticar comentaristas com Single Sign-On (SSO) e pode restringir a leitura e escrita de comentários a usuários SSO. O SSO seguro requer um servidor que crie um payload assinado para cada usuário. O FastComments não fornece uma integração SSO pronta para o Document360.

Consulte a [documentação de SSO](/guide-customizations-and-configuration.html#sso) e [Exigir SSO Para Visualizar Comentários](/guide-customizations-and-configuration.html#sso-require-to-view-comments).