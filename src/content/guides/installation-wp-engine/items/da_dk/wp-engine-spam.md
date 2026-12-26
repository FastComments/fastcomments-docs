Når FastComments-opsætningen er fuldført, sendes kommentarer ikke længere til WordPress. Widgetten sender hver kommentar fra besøgendes browser til FastComments, hvor den tjekkes for spam, før den vises.

#### Native WordPress-kommentar-endpoints

Pluginet blokerer de to native måder at indsende en kommentar til WordPress på. Forespørgsler til `wp-comments-post.php` og oprettelse af kommentarer via WordPress REST API afvises med et `403`-svar. Bots, der poster direkte til disse endpoints, tilføjer ikke længere rækker til `wp_comments`-tabellen.

Spam-plugins, der filtrerer den native WordPress-kommentarformular, såsom Akismet, tjekker ikke kommentarer, der postes via FastComments. Spamfiltrering udføres i stedet af FastComments.

#### Kommentarer importeret fra WordPress

Importen under opsætningen bevarer den status, hver kommentar havde i WordPress:

- Kommentarer, der er markeret som spam i WordPress, importeres som spam og forbliver skjulte.
- Kommentarer, der afventer moderation, importeres som ikke-godkendte og forbliver skjulte.
- Kommentarer i papirkurven importeres ikke.

#### Spamdetektion

Spamdetektion er aktiveret som standard og kører, når en kommentar postes. En kommentar, der detekteres som spam, skjules, indtil en moderator markerer den `Not Spam`. Kommentarer fra administratorer og moderatorer tjekkes ikke.

Detektoren lærer af moderation. At markere en kommentar `Spam` eller markere en detekteret kommentar `Not Spam` træner den. Indstillingen `Spam Filter` vælger, hvilken detektor der bruges:

- `Naïve Bayes (Shared)`: en klassifikator trænet af alle FastComments-konti.
- `Naïve Bayes (Isolated)`: en klassifikator, der kun trænes af moderationshandlingerne i din konto.
- `LLM`: en stor sprogmodel. Denne mulighed er tilgængelig på Flex, hvor den faktureres efter antal brugte tokens, og på Unlimited, hvor den er inkluderet.

FastComments vedligeholder også en tillidsfaktor for hver kommentator på siden, baseret på faktorer som hvor længe de har kommenteret, hvor mange kommentarer de har, og om deres kommentarer er blevet fastgjort. Spamfilteret er mindre strengt for kommentatorer med en høj tillidsfaktor.

Detektorerne og tillidsfaktoren er beskrevet i [Spamdetektion](/guide-moderation.html#spam-detection).

#### Indstillinger for høj spamvolumen

Følgende indstillinger findes på siden [Indstillinger for kommentarmoderation](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` afviser en kommentar, der ligner spam, og beder kommentatoren om at ændre den. Kommentaren gemmes ikke og kommer ikke i moderationskøen.
- `How to Handle Repeat Comments` tillader gentagne kommentarer, blokerer dem eller markerer dem som spam og holder dem til moderation.
- `Only Auto Approve Verified Comments` skjuler kommentarer fra kommentatorer, der ikke har bekræftet deres e-mailadresse, indtil en moderator godkender dem.
- `Automatically Remove Unverified Comments` sletter kommentarer, der stadig er ubekræftede efter en periode, du vælger. Ubekræftede kommentarer, som en moderator har godkendt, bevares.
- `Automatically Send Profane Comments to Spam` skjuler kommentarer, der matcher ordsortlisten, og markerer dem som spam i stedet for at maskere de matchede ord.

#### Spam og sidecachen

Kommentarer indlæses af widgetten i browseren og er ikke en del af den HTML, som WP Engine cacher. En kommentar, der markeres som spam eller fjernes, forsvinder fra siden uden at cachen ryddes.