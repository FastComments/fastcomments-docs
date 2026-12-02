Kajabi web stranice i landing stranice podržavaju Custom Code blok. Kajabi izvršava JavaScript u ovom bloku kada je omotan u `<script>` oznake, što uključuje FastComments isječak.

1. Iz Dashboarda otvorite `Website` tab i otvorite stranicu u uređivaču stranica. Landing stranice su navedene pod `Website` > `Landing Pages`.
2. Otvorite sekciju gdje bi se komentari trebali pojaviti i kliknite `Add block`.
3. Odaberite `Custom Code`.
4. Zalijepite sljedeći kod u polje `Code`.
5. Spremite stranicu.

[code-example-start config = {}; title = 'Kod za komentare na Kajabi stranici'; isFunctional = false; code-example-end]

Svaka stranica prima svoju vlastitu nit komentara, identificiranu adresom stranice.

Ne lijepite isječak u `Custom Code` područje na `Settings` tabu stranice. Kajabi ne prihvaća `<script>` oznake u tom polju.