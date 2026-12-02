Stiliziranje i ponašanje widgeta mogu se prilagoditi vašoj stranici, bilo na FastComments stranici za prilagodbu widgeta ili dodavanjem opcija u konfiguracijski objekt u isječku koda.

Pogledajte [Dokumentaciju za prilagodbu](/guide-customizations-and-configuration.html) za dostupne opcije.

Za prikaz prijavljenih Craft korisnika kao autora komentara koristite [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). SSO verifikacijski hash je HMAC-SHA256 hash izračunat s vašim FastComments API tajnim ključem, pa ga je potrebno generirati u server-side PHP kodu i proslijediti predlošku. Nemojte ga računati u JavaScriptu u pregledniku niti izlagati API tajni ključ u izlazu predloška.