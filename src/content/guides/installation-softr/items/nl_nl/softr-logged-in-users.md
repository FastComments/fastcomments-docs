De snippets in deze gids verbinden FastComments niet met Softr gebruikersaccounts. Bezoekers die zijn ingelogd op de Softr app zijn niet automatisch ingelogd bij FastComments.

Softr documenteert een `window.logged_in_user` object voor aangepaste code, met de eigenschappen `softr_user_email` en `softr_user_full_name`. Deze waarden worden in de browser uitgelezen en vormen geen bewijs van de identiteit van de bezoeker.

Het veilig verbinden van gebruikersaccounts vereist single sign-on (SSO) met een payload die op een server is ondertekend. Zie de [SSO Documentatie](/guide-customizations-and-configuration.html#sso).

Plaats geen FastComments API secret in een Custom Code blok. Code in het blok wordt naar de browser van elke bezoeker van de pagina verzonden.