Ta stran opisuje dodajanje FastComments v tečaj Brightspace, potem ko je skrbnik registriral orodje in ustvaril namestitev (deployment). Če orodje še ni registrirano, si najprej oglejte vodič za registracijo D2L.

<div class="screenshot white-bg">
    <div class="title">FastComments vgrajen kot tema enote v Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments znotraj enote v Brightspace, prikazani so nitkasti komentarji in izbirnik @-omenjanj" />
</div>

Brightspace ponuja dve izkušnji urejanja vsebine: **Classic Content** in **New Content Experience** (imenovana tudi **Lessons**). Obe podpirata FastComments, a se poti v meniju razlikujejo. Spodnji razdelki pokrivajo obe, kjer se razlikujejo.

#### Iskanje orodja FastComments

Orodje FastComments se pojavi na dveh mestih v urejevalniku vsebine tečaja:

1. Izbirnik dejavnosti, do katerega pridete prek gumba **Add Existing** pri modulu/enoti (v starejših različicah Brightspace označen kot **Add Existing Activities**). V trenutnih različicah Brightspace se FastComments prikaže neposredno v izbirniku; starejše različice ga imajo v podmeniju **External Learning Tools**. Obe poti dodata FastComments kot samostojno temo.
2. Pogovorno okno **Insert Stuff** v urejevalniku HTML, pod **LTI Advantage**. To vgradi FastComments v sredino teme HTML prek poteka LTI deep linking.

Če se FastComments ne prikaže v nobenem izbirniku, namestitev ni omogočena za organizacijsko enoto, ki vsebuje tečaj. Prosite skrbnika Brightspace, da odpre **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > orodje FastComments > **View Deployments**, odpre namestitev in pod **Org Units** doda organizacijsko enoto tečaja (ali starševsko organizacijsko enoto).

#### Dodajanje FastComments kot teme v modul

Classic Content:

1. Odprite tečaj in v navigacijski vrstici kliknite **Content**.
2. Izberite modul, v katerem naj bo razprava (ali ustvarite novega prek **Add a module**).
3. Kliknite **Add Existing** (starejši Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. V izbirniku kliknite **FastComments**. Brightspace ustvari temo v modulu in vas vrne v pogled vsebine.
5. Kliknite novo temo. Preimenujte jo v nekaj opisnega, npr. `FastComments Discussion`, z uporabo vgrajenega urejevalnika naslova.

New Content Experience (Lessons):

1. Odprite tečaj in kliknite **Content**.
2. Odprite enoto in lekcijo, v kateri naj bo razprava.
3. Kliknite **Add** > **Existing Activity** in izberite **FastComments** (starejši Brightspace: vgnezdeno pod **External Learning Tools**).
4. Dejavnost je dodana v lekcijo.
5. Kliknite naslov dejavnosti, da jo preimenujete.

Ko kateri koli uporabnik (učitelj ali študent) prvič odpre temo, FastComments inicializira nit za ta vir (resource link). Nit je vezana na ID vira, zato preimenovanje ali premikanje teme ne spremeni, katera nit se naloži.

#### Vgrajevanje FastComments v sredino teme HTML

Uporabite ta potek, kadar želite, da se komentarji prikažejo pod branjem, videom ali drugo vsebino na isti strani teme, namesto kot ločena tema.

1. Odprite ali ustvarite temo HTML v modulu/lekciji.
2. Kliknite **Edit HTML**, da odprete urejevalnik HTML v Brightspace.
3. Postavite kazalec tam, kjer naj se prikaže nit komentarjev.
4. Kliknite gumb **Insert Stuff** (ikona sestavljanke v orodni vrstici urejevalnika).
5. V pogovornem oknu Insert Stuff se pomaknite do **LTI Advantage** in kliknite **FastComments**.
6. FastComments vpraša po slogu komentiranja. Pustite **Comments** za nit komentarjev ali izberite **Collab Chat** (ali **Collab Chat + Comments**) in prilepite besedilo, ki naj ga študenti označujejo in komentirajo. Kliknite **Add**. Glejte [Slogi komentiranja](#lti-commenting-styles).
7. Brightspace se vrne v urejevalnik HTML z ogradi (placeholder), ki predstavlja LTI zagon. Kliknite **Save and Close** na temi.

Ko se tema naloži, Brightspace zamenja ograd z iframe, ki samodejno zažene FastComments prek LTI. Študenti vidijo nit razprave v sredini strani.

Ena tema HTML lahko vsebuje več deep-linked vgraditev FastComments. Vsaka vgraditev dobi svojo nit, ker vsaka deep povezava ustvari svoj ID vira.

#### Tema v modulu ali vgrajena hitra povezava

Izberite pristop **teme v modulu**, kadar:

- je razprava glavna dejavnost za ta korak v modulu;
- želite, da se tema prikaže v kazalu vsebine Brightspace, sledenju dokončanja in Class Progress.

Izberite pristop **vgrajene vgraditve**, kadar:

- naj bodo komentarji pod drugo vsebino na isti strani;
- ne želite ločenega elementa, ki ga je mogoče slediti pri dokončanju, v kazalu vsebine.

#### Vidnost, osnutek in pogoji za objavo

Nova tema FastComments je privzeto vidna študentom. Da jo skrijete med nastavljanjem:

1. V urejevalniku vsebine kliknite naslov teme (Classic) ali meni s tremi pikami pri dejavnosti (New Content Experience).
2. Nastavite stanje na **Draft** (Classic) ali izklopite **Visibility** (New Content Experience).

Teme v osnutku so študentom nevidne. Učitelji in asistenti jih še vedno vidijo z značko "Draft".

Če želite temo omejiti na določeno skupino ali sekcijo:

1. Odprite temo.
2. Kliknite meni naslova teme > **Edit Properties In-place** (Classic) ali **Edit** > **Restrictions** (New Content Experience).
3. Pod **Release Conditions** kliknite **Create**.
4. Izberite **Group enrollment** ali **Section enrollment**, izberite skupino/sekcijo in shranite.

Pogoji za objavo se seštevajo z lastnim preslikavanjem vlog FastComments. Študenti, ki teme ne vidijo, ne dobijo LTI zagona.

#### Kaj študenti vidijo ob prvem zagonu

Ko študent klikne temo (ali naloži temo HTML z vgraditvijo):

1. Brightspace v ozadju izvede LTI 1.3 zagon.
2. FastComments prejme ime, e-pošto, URL avatarja in vlogo v LMS študenta ter ga samodejno prijavi. Ni poziva za prijavo v FastComments.
3. Nit komentarjev za ta vir se izriše znotraj iframe v Brightspace.

Preslikava vlog ob zagonu:

- Brightspace `Administrator` postane FastComments **admin** za nit (polna moderacija, brisanje, blokiranje in dostop do nastavitev).
- Brightspace `Instructor` postane FastComments **moderator** (pripinjanje, skrivanje, brisanje, blokiranje).
- Vse ostale vloge (`Learner`, `TeachingAssistant` itd.) postanejo običajni komentatorji.

Komentarji se pripisujejo računu študenta v Brightspace. Če študent spremeni svoje ime ali avatar v Brightspace, se sprememba sinhronizira ob naslednjem LTI zagonu.

#### Omejitev javnega dostopa (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsak, ki ugane URL niti ali API končno točko, lahko vidi komentarje, tudi izven Brightspace. Za razprave v tečajih si skoraj zagotovo želite omejiti ogled na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditev pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato nastavite varnostno raven na **Secure SSO**, da se niti lahko naložijo samo prek podpisanega LTI zagona.

Glejte [Zaščita niti komentarjev z enotno prijavo](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za celoten postopek, vključno s tem, kako pravilo omejiti na eno domeno ali stran.

#### Višina iframe in spreminjanje velikosti

FastComments oddaja `org.imsglobal.lti.frameResize` postMessage ob vsakem izrisu niti in ob spremembah vsebine (nov komentar, razširitev odgovorov). Brightspace posluša to sporočilo in prilagodi višino iframe, da nit ni odrezana in ne prikazuje notranjega drsnika.

Če iframe ostane na fiksni nizki višini:

- Preverite, da se tečaj nalaga prek HTTPS. Poslušalnik postMessage v Brightspace zavrača vsebine z mešano vsebino.
- Preverite, da nobena razširitev brskalnika ne blokira kanala postMessage.
- Pri vgrajenih vgraditvah v temi HTML okoljski HTML ne sme oviti iframe v vsebnik s fiksno višino. Odstranite morebiten vgrajen `style="height: ..."` iz starševskega elementa.

#### Značilne pasti Brightspace

**Orodje se ne prikaže v izbirniku Add Existing.** Namestitev ni omogočena za organizacijsko enoto tega tečaja. Skrbnik mora dodati organizacijsko enoto (ali starševsko) na seznam **Org Units** namestitve. Sama registracija orodja ne zadošča; namestitev določa, kateri tečaji vidijo orodje.

**Neujemanje `deployment_id` ob zagonu.** FastComments TOFU-pripne prvi `deployment_id`, ki ga vidi za registracijo. Če skrbnik izbriše izvirno namestitev in ustvari novo, se zagoni iz nove namestitve zavrnejo z napako neujemanja namestitve. Rešitev je ponovna registracija FastComments (ustvarite nov URL registracije (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">dobite ga tukaj</a>) in znova izvedite Dynamic Registration); stari konfiguracijski zapis se zamenja.

**Orodje se zažene, a prikaže "Invalid LTI launch".** Tečaj je v drugi strukturi najemnika/organizacije, kot jo pokriva namestitev, ali pa je bila namestitev po registraciji onemogočena. Ponovno preverite **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > stikalo **Enabled** in seznam organizacijskih enot namestitve.

**Imena in vloge manjkajo znotraj FastComments.** Brightspace pošilja LTI zagone z zahtevki Names and Role Provisioning Services (NRPS). Če je bil tečaj nadgrajen iz starejše povezave LTI 1.1, zagonu manjkajo zahtevki `name` in `email`. Ponovno dodajte temo FastComments prek **Add Existing** (ne preseljujte stare povezave), da zagon uporabi LTI 1.3.

**Vgraditev prikaže prijavni zaslon namesto samodejnega SSO.** Tema HTML je bila vstavljena kot navaden `<iframe>`, ki kaže na FastComments, namesto prek **Insert Stuff** > **LTI Advantage**. Navadni iframe preskoči LTI zagon in uporabnike pripelje na javno stran FastComments. Izbrišite iframe in ga ponovno vstavite prek poteka Insert Stuff.