Os trechos de código neste guia não conectam o FastComments às contas de usuário do Softr. Visitantes autenticados no aplicativo Softr não são autenticados automaticamente no FastComments.

O Softr documenta um objeto `window.logged_in_user` para código personalizado, com as propriedades `softr_user_email` e `softr_user_full_name`. Esses valores são lidos no navegador e não são prova da identidade do visitante.

Conectar contas de usuário de forma segura requer single sign-on (SSO) com um payload assinado em um servidor. Consulte a [Documentação de SSO](/guide-customizations-and-configuration.html#sso).

Não coloque um segredo da API do FastComments em um bloco de Custom Code. O código no bloco é enviado ao navegador de todos os visitantes da página.