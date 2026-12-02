Dudina navodila za prilagojeno kodo priporočajo ustvarjanje varnostne kopije spletnega mesta pred dodajanjem prilagojene kode in testiranje kode najprej na ločeni testni strani.

Dudin predogled deluje prek HTTPS. Koda FastComments nalaga svoj skript prek HTTPS, zato je združljiva s predogledom in urejevalnikom.

Za predogled strani izven iframe urejevalnika spremenite povezavo urejevalnika v naslednjo obliko, kjer je `xxxxx` identifikator spletnega mesta iz vaše povezave urejevalnika:

[inline-code-attrs-start title = 'URL predogleda Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Niti komentarjev so identificirane po URL-ju strani. Nit, ustvarjena iz URL-ja predogleda, je ločena od niti na objavljeni strani, zato preverite končni rezultat na objavljenem spletnem mestu.

Duda Support ne odpravlja težav s prilagojeno kodo. Za težave z gradnikom komentarjev se obrnite na podporo FastComments.