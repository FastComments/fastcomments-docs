Stilizovanje i ponašanje vidžeta mogu se prilagoditi vašem sajtu, bilo na stranici za prilagođavanje FastComments vidžeta ili dodavanjem opcija u konfiguracioni objekat u snipetu.

Pogledajte [Dokumentaciju za prilagođavanje](/guide-customizations-and-configuration.html) za dostupne opcije.

Da biste prikazali prijavljene Craft korisnike kao autore komentara, koristite [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). SSO verifikacioni heš je HMAC-SHA256 heš koji se računa pomoću vašeg FastComments API tajnog ključa, pa se mora generisati u server-side PHP kodu i proslediti šablonu. Ne računajte ga u JavaScript-u u pregledaču i ne izlažite API tajni ključ u izlazu šablona.