FastComments također podržava LTI 1.3 dinamičku registraciju u Canvasu. Umjesto ručnog stvaranja Developer Key-a i kopiranja Client ID-a, Canvas registrira FastComments za vas, a registracijski kod povezuje ga s vašim FastComments računom.

#### Nabavite registracijski kod

1. Idite na <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">svoju FastComments LTI 1.3 stranicu za konfiguraciju</a>.
2. Ostavite **Platform** na **Auto-detect** i kliknite **Generate URL**.
3. Sačuvajte URL koji se pojavi. Kod je posljednji dio URL-a. Istječe 30 minuta nakon generiranja i može se koristiti samo jednom.

#### Registrirajte FastComments u Canvasu

1. Prijavite se u Canvas kao administrator i idite na **Admin** > vaš račun > **Apps** > **Manage**.
2. Kliknite **Install a New App**, odaberite **Dynamic Registration** i unesite ovaj **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas otvara FastComments zaslon koji traži registracijski kod. Zalijepite URL iz prethodnog koraka (ili samo kod na njegovom kraju) i kliknite **Connect**.
4. Pregledajte aplikaciju u Canvasu i završite instalaciju. FastComments zahtijeva postavljanja **Assignment View**, **Rich Content Editor** i **Link Selection** (stavka modula) te razinu privatnosti **Public**, tako da se imena, e-pošta i avatari koriste za prijavu studenata i instruktora.

Nova konfiguracija pojavljuje se na <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">vašoj FastComments Canvas LTI stranici</a>, a pokretanja rade na isti način kao kod konfiguracije napravljene s Developer Key-om. Nastavite s [Add to a Course](#canvas-lms-add-to-course).

Ako zaslon s kodom kaže da kod nije pronađen, istekao je ili je već iskorišten. Generirajte novi URL i pokušajte ponovno.