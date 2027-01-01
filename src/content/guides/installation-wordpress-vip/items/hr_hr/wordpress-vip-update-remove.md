#### Ažuriranje

Dodatak se ažurira zamjenom njegovog direktorija u repozitoriju. U novoj grani:

[inline-code-attrs-start title = 'Ažuriranje FastComments dodatka'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Pošaljite granu i otvorite pull zahtjeve kao kod prve instalacije. Dodatak otkriva novu verziju pri prvom WordPress zahtjevu nakon implementacije i po potrebi ažurira svoje tablice baze podataka. Veza s FastComments i postavke dodatka ostaju sačuvani.

Panel `Plugins` na VIP Dashboardu prikazuje dostupna ažuriranja za implementirane dodatke ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Uklanjanje

Deaktivacija dodatka uklanja token veze iz WordPress baze podataka i otkazuje događaj sinkronizacije. Ovaj kod izvršava se samo kada je dodatak deaktiviran na zaslonu `Plugins`. Uklanjanje retka iz `plugin-loader.php` ga ne pokreće, pa token i zakazani događaj ostaju u bazi podataka.

Za uklanjanje dodatka koji je aktiviran u kodu:

1. Uklonite red `wpcom_vip_load_plugin()` iz `/client-mu-plugins/plugin-loader.php` i implementirajte. Zadržite direktorij `plugins/fastcomments`.
2. Na zaslonu `Plugins`, kliknite `Activate` ispod FastComments ako je dodatak neaktivan, a zatim kliknite `Deactivate`.
3. Izbrišite direktorij `plugins/fastcomments` iz repozitorija i implementirajte.

Komentari koji su sinkronizirani s WordPressom ostaju u WordPress bazi podataka, a odjeljak za komentare teme ponovno se prikazuje. Komentari u vašem FastComments računu ne brišu se. Za prethodno kopiranje nedavnih komentara u WordPress, pokrenite `Manually Sync` prije uklanjanja dodatka.