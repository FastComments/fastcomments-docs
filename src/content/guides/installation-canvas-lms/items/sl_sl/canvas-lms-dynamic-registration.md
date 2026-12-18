FastComments podpira tudi LTI 1.3 dinamično registracijo v Canvasu. Namesto da bi ročno ustvarili razvijalski ključ in kopirali ID odjemalca, Canvas registrira FastComments za vas, registracijska koda pa ga poveže z vašim FastComments računom.

#### Pridobitev registracijske kode

1. Pojdite na <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">svojo stran za konfiguracijo FastComments LTI 1.3</a>.
2. Pustite **Platform** na **Auto-detect** in kliknite **Generate URL**.
3. Shranite URL, ki se prikaže. Koda je zadnji del tega URL-ja. Poteče 30 minut po generiranju in deluje samo enkrat.

#### Registracija FastComments v Canvasu

1. Prijavite se v Canvas kot skrbnik in pojdite na **Admin** > vaš račun > **Apps** > **Manage**.
2. Kliknite **Install a New App**, izberite **Dynamic Registration** in vnesite ta **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas odpre FastComments zaslon, ki zahteva registracijsko kodo. Prilepite URL iz prejšnjega koraka (ali samo kodo na njegovem koncu) in kliknite **Connect**.
4. Preglejte aplikacijo v Canvasu in dokončajte namestitev. FastComments zahteva postavitve **Assignment View**, **Rich Content Editor** in **Link Selection** (element modula) ter raven zasebnosti **Public**, zato se imena, e-poštni naslovi in avatarji uporabljajo za prijavo študentov in inštruktorjev.

Nova konfiguracija se prikaže na <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">vaši FastComments Canvas LTI strani</a>, zagoni pa delujejo enako kot pri konfiguraciji, ustvarjeni z razvijalskim ključem. Nadaljujte z [Add to a Course](#canvas-lms-add-to-course).

Če zaslon s kodo sporoči, da kode ni bilo mogoče najti, je koda potekla ali pa je bila že uporabljena. Generirajte nov URL in poskusite znova.