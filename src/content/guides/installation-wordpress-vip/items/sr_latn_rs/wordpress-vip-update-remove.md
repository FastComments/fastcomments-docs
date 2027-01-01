#### Ažuriranje

Plugin se ažurira zamenom njegovog direktorijuma u repozitorijumu. U novoj grani:

[inline-code-attrs-start title = 'Ažuriraj FastComments plugin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Pošaljite granu i otvorite pull zahteve kao kod prve instalacije. Plugin detektuje novu verziju pri prvom WordPress zahtevu nakon deploymenta i ažurira svoje tabele u bazi ako je potrebno. Konekcija sa FastComments i podešavanja plugina se zadržavaju.

Panel `Plugins` na VIP Dashboard-u prikazuje dostupna ažuriranja za deployovane pluginove ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Uklanjanje

Deaktivacija plugina uklanja connection token iz WordPress baze i otkazuje sync event. Ovaj kod se izvršava samo kada se plugin deaktivira na ekranu `Plugins`. Uklanjanje linije iz `plugin-loader.php` ga ne pokreće, pa token i zakazani event ostaju u bazi.

Da uklonite plugin koji je aktiviran u kodu:

1. Uklonite liniju `wpcom_vip_load_plugin()` iz `/client-mu-plugins/plugin-loader.php` i uradite deploy. Zadržite direktorijum `plugins/fastcomments`.
2. Na ekranu `Plugins`, kliknite `Activate` ispod FastComments ako je plugin neaktivan, a zatim kliknite `Deactivate`.
3. Obrišite direktorijum `plugins/fastcomments` iz repozitorijuma i uradite deploy.

Komentari koji su sinhronizovani sa WordPress-om ostaju u WordPress bazi, a sekcija za komentare teme se ponovo prikazuje. Komentari u vašem FastComments nalogu se ne brišu. Da prvo kopirate nedavne komentare u WordPress, pokrenite `Manually Sync` pre uklanjanja plugina.