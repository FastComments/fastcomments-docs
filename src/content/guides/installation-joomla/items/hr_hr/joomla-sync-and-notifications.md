**Sync and Notifications** kartica dodatka održava FastComments ažuriranim s vašim člancima i šalje e-poštu autorima o novim komentarima. Obje funkcije zahtijevaju API Secret.

<div class="screenshot white-bg">
    <div class="title">Postavke sinkronizacije i obavijesti</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Postavke sinkronizacije i obavijesti" />
</div>

## Sinkronizacija stranica

Kada je **Sync Pages** uključen (zadano), spremanje članka ažurira njegov naslov i URL u FastComments, tako da nadzorna ploča za moderaciju te moduli Recent Discussions i Top Pages prikazuju trenutni naslov. Brisanje članka, njegovim pražnjenjem iz smeća, briše njegove komentare u FastComments. Nit koju drugi članak još uvijek koristi putem Thread Identifiera ne briše se.

## E-pošta autorima

Kada je **Email Authors** uključen, dodatak šalje e-poštu autoru članka kada se odobri novi komentar na članak. Koristi Joomla postavke pošte. Dodatak prima komentare putem FastComments webhooka:

1. U svom FastComments računu idite na [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Dodajte webhook za nove i ažurirane komentare s ovim URL-om, zamijenivši `example.com` adresom vaše stranice:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Dodatak provjerava HMAC potpis svakog zahtjeva pomoću vašeg API Secreta i odbija nepotpisane zahtjeve s HTTP 403.

Svaki komentar šalje najviše jednu e-poruku. Komentar koji čeka moderaciju šalje svoju e-poruku kada se odobri, ako se to dogodi u roku od jednog dana od objave. Spam i komentari autora članka ne šalju e-poruku.