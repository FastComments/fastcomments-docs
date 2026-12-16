Neocities pošilja glavo `Content-Security-Policy` s vsako stranjo. Ta glava omejuje, katere zunanje vire lahko stran naloži in s katerimi se lahko poveže.

Do 31. oktobra 2026 je politika za brezplačne račune blokirala skripte pri zahtevanju podatkov z drugih spletnih strani in blokirala obrazce pri pošiljanju na druge spletne strani. Widgeti za komentarje, ki so bili odvisni od katerega koli od teh, niso delovali na brezplačnih računih.

Od tega datuma brezplačni računi uporabljajo sproščeno politiko:

[inline-code-attrs-start title = 'Neocities Content-Security-Policy za brezplačne račune'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Koda FastComments naloži en skript iz `cdn.fastcomments.com` in prikaže odsek za komentarje v iframe, ki ga streže `fastcomments.com`. Ta politika dovoljuje oboje. Ni potreben paket Supporter in ni treba spremeniti spletnega mesta.

Če se odsek za komentarje ne prikaže, odprite razvijalsko konzolo brskalnika na strani in preverite sporočila, ki omenjajo `Content-Security-Policy`.