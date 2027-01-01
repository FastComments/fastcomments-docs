Fragmenty kodu w tym przewodniku nie łączą FastComments z kontami użytkowników Softr. Odwiedzający zalogowani do aplikacji Softr nie są automatycznie zalogowani do FastComments.

Softr dokumentuje obiekt `window.logged_in_user` dla niestandardowego kodu, z właściwościami `softr_user_email` i `softr_user_full_name`. Wartości te są odczytywane w przeglądarce i nie stanowią dowodu tożsamości odwiedzającego.

Bezpieczne połączenie kont użytkowników wymaga logowania jednokrotnego (SSO) z danymi podpisanymi na serwerze. Zobacz [Dokumentację SSO](/guide-customizations-and-configuration.html#sso).

Nie umieszczaj sekretnego klucza API FastComments w bloku Custom Code. Kod w tym bloku jest wysyłany do przeglądarki każdego odwiedzającego stronę.