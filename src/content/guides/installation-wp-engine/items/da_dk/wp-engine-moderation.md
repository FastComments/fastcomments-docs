Kommentarer modereres på FastComments-siden [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) i stedet for på `Comments`-skærmen i WordPress-admin. FastComments-plugin-siden i WordPress-admin linker til den. Den fulde reference er [Moderationsguiden](/guide-moderation.html).

#### Vælg hvor meget der gennemses

Antallet af kommentarer, der skal gennemses, afhænger af godkendelsesindstillingerne på siden [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` viser kommentarer, så snart de er sendt, medmindre de registreres som spam. Med denne indstilling slået fra er hver kommentar skjult, indtil en moderator godkender den.
- `Only Auto Approve For Approved Users` kræver kun godkendelse af en kommentators første kommentar. Når en af deres kommentarer er blevet godkendt, vises deres senere kommentarer uden gennemgang.
- `Only Auto Approve Verified Comments` kræver kun godkendelse af kommentarer fra kommentatorer, der ikke har bekræftet deres e-mailadresse.
- `Automatically Un-Approve Flagged Comments` skjuler en kommentar, efter den er blevet markeret af det antal læsere, du har angivet, så læserne kan fjerne en kommentar, før en moderator ser den.

Disse indstillinger er beskrevet i [How Approvals Work](/guide-moderation.html#moderation-approvals) og [Flagging](/guide-moderation.html#flagging).

#### Arbejd dig gennem køen

- Massehandlinger godkender, sletter, markerer som spam eller markerer som gennemgået alle valgte kommentarer. `Select All` kan udvides til alle kommentarer, der matcher det aktuelle filter, ikke kun kommentarerne på den aktuelle side. Se [Bulk Actions](/guide-moderation.html#bulk-actions).
- En kommentator kan udelukkes fra enhver af deres kommentarer, via e-mailadresse eller IP-adresse, enten permanent eller med et shadow ban. Se [Banning Users](/guide-moderation.html#banning-users).
- Moderationssiden har [tastaturgenveje](/guide-moderation.html#keyboard-shortcuts), [filtre](/guide-moderation.html#filters) og [søgning](/guide-moderation.html#search).
- Bandeord maskeres automatisk ved hjælp af en sortliste over ord, som du kan redigere. Se [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderationshandlinger anvendes straks på besøgende, der har siden åben. WP Engine-cachen behøver ikke at blive ryddet, da kommentarer ikke er en del af den cachede HTML.

#### Moderering via e-mail

Administratorer og moderatorer kan modtage en opsummerings-e-mail dagligt, ugentligt eller månedligt. Opsummeringen viser de tre seneste kommentarer, der skal gennemses. Hver af dem har links, der godkender den, markerer den som spam eller åbner den til besvarelse, uden at man skal logge ind først. Frekvensen indstilles på siden [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Se [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Disse e-mails sendes af FastComments og bruger ikke e-mailkonfigurationen på WordPress-siden.

#### Moderering fra opslaget

En moderator, der er logget ind, kan handle på en kommentar fra kommentartråden på selve opslaget: fastgøre, redigere, slette, slette og udelukke kommentatoren, godkende eller skjule samt markere som spam eller ikke-spam. `Close Thread` i menuen øverst i kommentarområdet stopper nye kommentarer på det opslag. Se [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Et opslag med `Allow comments` slået fra i WordPress-editoren viser sine eksisterende kommentarer som skrivebeskyttede.

#### Fordeling af arbejdet

- Moderatorer tilføjes med et navn og en e-mailadresse på siden [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). De behøver ikke en WordPress-konto på WP Engine-siden. Se [Adding Moderators](/guide-moderation.html#moderators-adding).
- Når pluginets SSO-indstilling er aktiveret, logges WordPress-brugere ind på kommentar-widgetten med deres WordPress-konto. Tilføj dine WordPress-administratorer til [Users & Administrators](https://fastcomments.com/auth/my-account/users) og dine moderatorer til Comment Moderators med de samme e-mailadresser.
- Moderatorsiden viser for hver moderator antallet af godkendte, gennemgåede, slettede, redigerede og som spam markerede kommentarer samt antallet af udelukkede brugere. Se [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) begrænser, hvilke kommentarer en moderator ser.

#### Automatiseret og administreret moderering

[AI Agents](/guide-ai-agents.html) reagerer på hændelser som en ny kommentar eller en flaggrænse og kan markere spam, udelukke brugere og skrive svar. Hver agent starter i dry run-tilstand, hvor den registrerer de handlinger, den ville udføre, uden at udføre dem.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) er moderering af din kø af FastComments-moderatorer efter dine retningslinjer.