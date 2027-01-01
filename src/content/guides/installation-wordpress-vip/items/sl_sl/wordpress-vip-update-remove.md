#### Posodabljanje

Vtičnik se posodobi z zamenjavo njegove mape v repozitoriju. V novi veji:

[inline-code-attrs-start title = 'Posodobitev vtičnika FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Vejo pošljite in odprite pull zahtevke, kot pri prvi namestitvi. Vtičnik zazna novo različico ob prvi WordPress zahtevi po namestitvi in po potrebi posodobi svoje tabel v podatkovni bazi. Povezava do FastComments in nastavitve vtičnika se ohranijo.

Plošča `Plugins` na VIP Dashboard prikazuje razpoložljive posodobitve za nameščene vtičnike ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Odstranjevanje

Deaktivacija vtičnika odstrani žeton povezave iz WordPress podatkovne baze in prekliče dogodek sinhronizacije. Ta koda se izvede le, ko je vtičnik deaktiviran na zaslonu `Plugins`. Odstranitev vrstice iz `plugin-loader.php` je ne izvede, zato žeton in načrtovani dogodek ostanejo v podatkovni bazi.

Za odstranitev vtičnika, ki je bil aktiviran v kodi:

1. Odstranite vrstico `wpcom_vip_load_plugin()` iz `/client-mu-plugins/plugin-loader.php` in namestite. Mapo `plugins/fastcomments` obdržite.
2. Na zaslonu `Plugins` kliknite `Activate` pod FastComments, če je vtičnik neaktiven, nato pa kliknite `Deactivate`.
3. Izbrišite mapo `plugins/fastcomments` iz repozitorija in namestite.

Komentarji, ki so bili sinhronizirani v WordPress, ostanejo v WordPress podatkovni bazi, komentarjev del teme pa je spet prikazan. Komentarji v vašem FastComments računu niso izbrisani. Če želite najprej kopirati nedavne komentarje v WordPress, zaženite `Manually Sync`, preden odstranite vtičnik.