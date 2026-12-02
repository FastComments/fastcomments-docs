Duda-je smernice za prilagođeni kod preporučuju pravljenje rezerve sajta pre dodavanja prilagođenog koda, i testiranje koda prvo na posebnoj test stranici.

Duda-je pregled radi preko HTTPS-a. FastComments kod učitava svoju skriptu preko HTTPS-a, tako da je kompatibilan sa pregledom i editorom.

Da biste pregledali stranicu van iframe-a editora, promenite link editora u sledeći oblik, gde je `xxxxx` identifikator sajta iz vašeg editor linka:

[inline-code-attrs-start title = 'Duda URL pregleda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Niti komentara se identifikuju po URL-u stranice. Nit kreirana sa URL-a pregleda je odvojena od niti na objavljenoj stranici, pa proverite konačni rezultat na objavljenom sajtu.

Duda podrška ne rešava probleme sa prilagođenim kodom. Za probleme sa vidžetom za komentare, kontaktirajte FastComments podršku.