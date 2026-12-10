FastComments ondersteunt ook LTI 1.3 Dynamic Registration in Canvas. In plaats van handmatig een Developer Key aan te maken en een Client ID te kopiëren, registreert Canvas FastComments voor je, en verbindt een registratiecode het met je FastComments-account.

#### Een registratiecode verkrijgen

1. Ga naar <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">je FastComments LTI 1.3 Configuratiepagina</a>.
2. Laat **Platform** op **Auto-detect** staan en klik op **Generate URL**.
3. Bewaar de URL die verschijnt. De code is het laatste deel ervan. Deze verloopt 30 minuten nadat je hem hebt gegenereerd en werkt één keer.

#### FastComments registreren in Canvas

1. Log in bij Canvas als beheerder en ga naar **Admin** > je account > **Apps** > **Manage**.
2. Klik op **Install a New App**, kies **Dynamic Registration** en voer deze **Dynamic Registration URL** in:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas opent een FastComments-scherm waarin om een registratiecode wordt gevraagd. Plak de URL uit de vorige stap (of alleen de code aan het einde ervan) en klik op **Connect**.
4. Controleer de app in Canvas en voltooi de installatie. FastComments vraagt de **Assignment View**- en **Rich Content Editor**-plaatsingen en het **Public**-privacyniveau aan, dus namen, e-mails en avatars worden gebruikt om studenten en docenten in te loggen.

De nieuwe configuratie verschijnt op <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">je FastComments Canvas LTI-pagina</a>, en launches werken op dezelfde manier als bij een configuratie gemaakt met een Developer Key. Ga verder met [Add to a Course](#canvas-lms-add-to-course).

Als het codescherm aangeeft dat de code niet gevonden is, is deze verlopen of al eerder gebruikt. Genereer een nieuwe URL en probeer het opnieuw.