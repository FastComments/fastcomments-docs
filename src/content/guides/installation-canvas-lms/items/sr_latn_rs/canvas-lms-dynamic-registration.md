FastComments takođe podržava LTI 1.3 dinamičku registraciju u Canvasu. Umesto da ručno napravite Developer Key i kopirate Client ID, Canvas sam registruje FastComments za vas, a registracioni kod ga povezuje sa vašim FastComments nalogom.

#### Preuzmite registracioni kod

1. Idite na <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">vašu FastComments LTI 1.3 stranicu za konfiguraciju</a>.
2. Ostavite **Platform** na **Auto-detect** i kliknite **Generate URL**.
3. Sačuvajte URL koji se pojavi. Kod je poslednji deo tog URL-a. Ističe 30 minuta nakon generisanja i može se iskoristiti samo jednom.

#### Registrujte FastComments u Canvasu

1. Prijavite se na Canvas kao administrator i idite na **Admin** > vaš nalog > **Apps** > **Manage**.
2. Kliknite **Install a New App**, izaberite **Dynamic Registration** i unesite ovaj **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas otvara FastComments ekran koji traži registracioni kod. Nalepite URL iz prethodnog koraka (ili samo kod na njegovom kraju) i kliknite **Connect**.
4. Pregledajte aplikaciju u Canvasu i završite instalaciju. FastComments zahteva plasmane **Assignment View**, **Rich Content Editor** i **Link Selection** (stavka modula) kao i nivo privatnosti **Public**, tako da se imena, imejlovi i avatari koriste za prijavu studenata i instruktora.

Nova konfiguracija se pojavljuje na <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">vašoj FastComments Canvas LTI stranici</a>, a pokretanja rade na isti način kao kod konfiguracije napravljene pomoću Developer Key-a. Nastavite sa [Dodavanje u kurs](#canvas-lms-add-to-course).

Ako ekran za kod kaže da kod nije pronađen, on je istekao ili je već iskorišćen. Generišite novi URL i pokušajte ponovo.