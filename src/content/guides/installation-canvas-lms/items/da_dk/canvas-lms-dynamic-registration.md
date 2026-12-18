FastComments understøtter også LTI 1.3 Dynamic Registration i Canvas. I stedet for at oprette en Developer Key og kopiere et Client ID i hånden, registrerer Canvas FastComments for dig, og en registreringskode forbinder det til din FastComments-konto.

#### Få en registreringskode

1. Gå til <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">din FastComments LTI 1.3-konfigurationsside</a>.
2. Lad **Platform** stå på **Auto-detect**, og klik på **Generate URL**.
3. Gem den URL, der vises. Koden er den sidste del af den. Den udløber 30 minutter efter, du har genereret den, og kan kun bruges én gang.

#### Registrér FastComments i Canvas

1. Log ind på Canvas som administrator og gå til **Admin** > din konto > **Apps** > **Manage**.
2. Klik på **Install a New App**, vælg **Dynamic Registration**, og indtast denne **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas åbner et FastComments-skærmbillede, der beder om en registreringskode. Indsæt URL'en fra det forrige trin (eller kun koden i slutningen af den), og klik på **Connect**.
4. Gennemgå appen i Canvas og gennemfør installationen. FastComments anmoder om placeringerne **Assignment View**, **Rich Content Editor** og **Link Selection** (modul-element) samt privatlivsniveauet **Public**, så navne, e-mails og avatarer bruges til at logge studerende og undervisere ind.

Den nye konfiguration vises på <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">din FastComments Canvas LTI-side</a>, og opstart fungerer på samme måde som en konfiguration oprettet med en Developer Key. Fortsæt med [Add to a Course](#canvas-lms-add-to-course).

Hvis kodeskærmen siger, at koden ikke blev fundet, er den udløbet eller allerede brugt. Generér en ny URL, og prøv igen.