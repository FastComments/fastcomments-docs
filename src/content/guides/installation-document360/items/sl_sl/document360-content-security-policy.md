Document360 ima neobvezno nastavitev Content Security Policy (CSP), ki omejuje, katere zunanje vire lahko spletna stran baze znanja naloži. Če je omogočena, dodajte domene FastComments v pravilnik. Če ni omogočena, spremembe niso potrebne.

1. V portalu baze znanja pojdite na `Settings` > `Knowledge base site` > `Security`.
2. Dodajte `https://cdn.fastcomments.com` v polje `Script source`.
3. Dodajte `https://fastcomments.com` v polje `Frame source`.
4. Kliknite `Save`.

Več domen v istem polju ločite z vejicami.

Za račune FastComments v regiji EU uporabite `https://cdn-eu.fastcomments.com` in `https://eu.fastcomments.com`.

Če se pripomoček ne prikaže, odprite razvijalsko konzolo brskalnika na strani članka in preverite sporočila, ki omenjajo `Content-Security-Policy`.