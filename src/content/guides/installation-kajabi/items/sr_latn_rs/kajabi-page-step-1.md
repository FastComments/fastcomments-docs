Kajabi veb stranice i landing stranice podržavaju Custom Code blok. Kajabi izvršava JavaScript u ovom bloku kada je umotan u `<script>` tagove, što FastComments isječak uključuje.

1. Iz Dashboard-a, otvorite `Website` tab i otvorite stranicu u uređivaču stranica. Landing stranice su navedene pod `Website` > `Landing Pages`.
2. Otvorite sekciju u kojoj bi komentari trebalo da se pojave i kliknite `Add block`.
3. Izaberite `Custom Code`.
4. Nalepite sledeći kod u polje `Code`.
5. Sačuvajte stranicu.

[code-example-start config = {}; title = 'Kod za komentare Kajabi stranice'; isFunctional = false; code-example-end]

Svaka stranica dobija svoju zasebnu nit komentara, identifikovanu adresom stranice.

Ne lepite isječak u `Custom Code` oblast na `Settings` tabu stranice. Kajabi ne prihvata `<script>` tagove u tom polju.