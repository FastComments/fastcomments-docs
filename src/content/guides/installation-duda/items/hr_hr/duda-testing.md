Dudaove smjernice za prilagođeni kod preporučuju izradu sigurnosne kopije stranice prije dodavanja prilagođenog koda te testiranje koda na zasebnoj testnoj stranici.

Dudin pregled radi preko HTTPS-a. FastComments kod učitava svoju skriptu preko HTTPS-a, pa je kompatibilan s pregledom i uređivačem.

Za pregled stranice izvan iframea uređivača, promijenite poveznicu uređivača u sljedeći oblik, gdje je `xxxxx` identifikator stranice iz vaše poveznice uređivača:

[inline-code-attrs-start title = 'Duda URL pregleda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Niti komentara identificiraju se preko URL-a stranice. Nit stvorena iz URL-a pregleda odvojena je od niti na objavljenoj stranici, stoga provjerite konačni rezultat na objavljenoj stranici.

Duda podrška ne rješava probleme s prilagođenim kodom. Za probleme s widgetom za komentare obratite se FastComments podršci.