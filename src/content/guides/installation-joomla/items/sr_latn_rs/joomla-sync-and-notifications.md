Tab **Sync and Notifications** dodatka održava FastComments ažurnim sa vašim člancima i šalje e-poštu autorima o novim komentarima. Obe funkcije zahtevaju API Secret.

<div class="screenshot white-bg">
    <div class="title">Podešavanja sinhronizacije i obaveštenja</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Podešavanja sinhronizacije i obaveštenja" />
</div>

## Sinhronizacija stranica

Kada je **Sync Pages** uključena (podrazumevano), čuvanje članka ažurira njegov naslov i URL u FastComments, tako da kontrolna tabla za moderaciju i moduli Recent Discussions i Top Pages prikazuju trenutni naslov. Brisanje članka, pražnjenjem korpe za smeće, briše njegove komentare u FastComments. Nit koju drugi članak i dalje koristi putem Thread Identifier-a se ne briše.

## E-pošta autorima

Kada je **Email Authors** uključena, dodatak šalje e-poštu autoru članka kada se odobri novi komentar na tom članku. Koristi mail podešavanja Joomla-e. Dodatak prima komentare putem FastComments webhook-a:

1. U svom FastComments nalogu idite na [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Dodajte webhook za nove i ažurirane komentare sa ovim URL-om, zamenivši `example.com` adresom vašeg sajta:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Dodatak proverava HMAC potpis svakog zahteva pomoću vašeg API Secret-a i odbija nepotpisane zahteve sa HTTP 403.

Svaki komentar šalje najviše jednu e-poštu. Komentar koji čeka moderaciju šalje svoju e-poštu kada se odobri, ako se to dogodi u roku od jednog dana od objavljivanja. Spam i komentari autora članka ne pokreću e-poštu.