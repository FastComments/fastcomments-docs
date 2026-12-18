#### Navigér til LTI-konfiguration

Gå til <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">din FastComments LTI-konfiguration</a>.

Opsætningssiden bruger en guidet wizard, der fører dig gennem hvert trin. Du starter ved **Trin 1: Opret**.

#### Opret en ny LTI-konfiguration

Udfyld følgende felter:

- **Konfigurationsnavn** - en valgfri etiket til at identificere denne konfiguration (nyttig, hvis du forbinder flere Canvas-instanser).
- **Platform-URL** - din Canvas-instans' URL (f.eks. `https://yourschool.instructure.com`). Dette felt er påkrævet.

#### Vælg placeringer

Under Platform-URL kan du vælge, hvor FastComments vises i dine Canvas-kurser. Begge placeringer er aktiveret som standard:

- **Assignment View** - kommentarer vises automatisk under opgaver.
- **Rich Content Editor-knap** - undervisere kan indlejre FastComments i Sider, Quizzer og Meddelelser via værktøjslinjeknappen i Rich Content Editor.

Du kan aktivere én eller begge. Mindst én placering skal være aktiveret.

FastComments er også altid tilgængelig som et modulelement (**Modules > + > External Tool**), hvilket er den måde, undervisere normalt tilføjer en Collab Chat-læsning på. Se [Kommentarstilarter](#canvas-lms-commenting-styles).

Klik på **Create Configuration**.

#### Kopiér konfigurations-URL'en

Efter oprettelse af konfigurationen går wizarden videre til **Trin 2: Forbind**. En fremtrædende **Configuration URL** vises øverst på siden med en **Copy**-knap.

Kopiér denne URL. Du får brug for den i næste trin for at oprette en Developer Key i Canvas.

Siden viser også nummererede instruktioner for, hvad du skal gøre i Canvas, samt felter til at indtaste **Client ID** og valgfri **Deployment ID**, når du har dem.