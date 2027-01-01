Predpomnilnik strani WordPress VIP privzeto shranjuje odgovore `200` za 30 minut ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Widget FastComments se izriše v brskalniku obiskovalca: predpomnjeni HTML vsebuje element `<div id="fastcomments-widget">` in skripto, ki se nalaga iz `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za račune EU). Za obiskovalce, ki niso prijavljeni v WordPress, konfiguracija widgeta na strani identificira samo objavo, zato lahko ista predpomnjena stran streže vsem. Novi komentarji se prikažejo brez izpraznitve predpomnilnika.

#### Prijavljeni uporabniki in SSO

Ko je omogočena možnost SSO vtičnika, vsaka stran vključuje SSO payload za prijavljenega uporabnika WordPress. Zahteve prijavljenih uporabnikov WordPress obidejo predpomnilnik strani, zato strani, ki vsebuje SSO payload enega uporabnika, ni mogoče streči drugemu obiskovalcu.

Isto pravilo velja za nastavitveno stran vtičnika in njene zahteve REST API, ki se pošiljajo s prijavnim piškotkom administratorja.

#### Izpraznitev predpomnilnika po nastavitvi

Strani, predpomnjene pred zaključkom nastavitve FastComments, vsebujejo prejšnji odsek za komentarje teme, dokler ne poteče njihov vnos v predpomnilniku. Za takojšnjo posodobitev določenih strani uporabite ena od [orodij za izpraznitev predpomnilnika strani](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Skrbniška orodna vrstica WordPress: odprite objavo, medtem ko ste prijavljeni, in kliknite `Purge Page Cache`.
- Skrbniški vmesnik WordPress: pojdite na `VIP > Purge Cache`, izberite `Purge a specific URL` in vnesite celoten URL.
- VIP Dashboard: izberite okolje, pojdite na `Performance > Cache`, vnesite do 4.000 URL-jev, enega na vrstico, in izberite `Purge`.
- VIP-CLI: posredujte URL-je ukazu `cache purge-url`:

[inline-code-attrs-start title = 'Izpraznitev objav z VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` ima tudi možnost izpraznitve predpomnilnika celotnega spletnega mesta. WordPress VIP opozarja, da lahko popolna izpraznitev povzroči začasno nestabilnost in težave z zmogljivostjo. Predpomnjene strani se brez tega posodobijo v 30 minutah.