Ustawienia dostępu czytelników `Private` i `Mixed` w Document360 kontrolują, kto może otworzyć artykuł. Nie kontrolują one dostępu do komentarzy, które są przechowywane w FastComments. Domyślnie dane komentarzy w FastComments są publicznie dostępne.

Kod w tym przewodniku nie przekazuje zalogowanego czytelnika Document360 do FastComments. Czytelnicy prywatnej bazy wiedzy komentują w taki sam sposób jak czytelnicy publicznej.

FastComments może uwierzytelniać komentujących za pomocą Single Sign-On (SSO) i może ograniczać odczyt oraz zapis komentarzy do użytkowników SSO. Bezpieczne SSO wymaga serwera, który tworzy podpisany payload dla każdego użytkownika. FastComments nie zapewnia gotowej integracji SSO dla Document360.

Zobacz [dokumentację SSO](/guide-customizations-and-configuration.html#sso) oraz [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).