Zavihek **Sync and Notifications** vtičnika ohranja FastComments posodobljen z vašimi članki in pošilja avtorjem e-pošto o novih komentarjih. Obe funkciji potrebujeta API Secret.

<div class="screenshot white-bg">
    <div class="title">Nastavitve Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Nastavitve Sync and Notifications" />
</div>

## Sinhronizacija strani

Ko je **Sync Pages** vklopljena (privzeto), shranjevanje članka posodobi njegov naslov in URL v FastComments, tako da nadzorna plošča za moderiranje ter modula Recent Discussions in Top Pages prikazujejo trenutni naslov. Brisanje članka, tako da ga izpraznite iz koša, izbriše njegove komentarje v FastComments. Nit, ki jo še uporablja drug članek prek Thread Identifier, ni izbrisana.

## E-pošta avtorjem

Ko je **Email Authors** vklopljena, vtičnik pošlje e-pošto avtorju članka, ko je nov komentar na članku odobren. Uporablja Joomla nastavitve pošte. Vtičnik prejema komentarje prek FastComments webhooka:

1. V svojem FastComments računu pojdite na [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Dodajte webhook za nove in posodobljene komentarje s tem URL-jem, pri čemer zamenjajte `example.com` z naslovom vašega spletnega mesta:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Vtičnik preveri HMAC podpis vsake zahteve z vašim API Secret in zavrne nepodpisane zahteve s HTTP 403.

Vsak komentar pošlje največ eno e-poštno sporočilo. Komentar, ki čaka na moderiranje, pošlje svoje sporočilo, ko je odobren, če se to zgodi v enem dnevu od objave. Neželena pošta in komentarji avtorja članka ne sprožijo e-pošte.