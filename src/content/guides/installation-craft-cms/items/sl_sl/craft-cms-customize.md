Stil in vedenje pripomočka je mogoče prilagoditi vaši spletni strani, bodisi na strani za prilagoditve FastComments pripomočka bodisi z dodajanjem možnosti konfiguracijskemu objektu v odrezku.

Glejte [dokumentacijo za prilagoditve](/guide-customizations-and-configuration.html) za razpoložljive možnosti.

Za prikaz prijavljenih Craft uporabnikov kot avtorjev komentarjev uporabite [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). SSO verifikacijski zgoščevalni kodirni niz je HMAC-SHA256 hash, izračunan z vašim FastComments API skrivnim ključem, zato ga je treba generirati v strežniški PHP kodi in posredovati predlogi. Ne izračunavajte ga v brskalnikovem JavaScriptu in ne razkrivajte API skrivnega ključa v izhodu predloge.