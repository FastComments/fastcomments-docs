Le pagine del sito e le landing page di Kajabi supportano un blocco Custom Code. Kajabi esegue JavaScript in questo blocco quando è racchiuso in tag `<script>`, come include lo snippet di FastComments.

1. Dalla Dashboard, apri la scheda `Website` e apri la pagina nell'editor delle pagine. Le landing page sono elencate sotto `Website` > `Landing Pages`.
2. Apri la sezione in cui devono apparire i commenti e clicca `Add block`.
3. Seleziona `Custom Code`.
4. Incolla il seguente codice nel campo `Code`.
5. Salva la pagina.

[code-example-start config = {}; title = 'Codice Commenti per Pagine Kajabi'; isFunctional = false; code-example-end]

Ogni pagina riceve il proprio thread di commenti, identificato dall'indirizzo della pagina.

Non incollare lo snippet nell'area `Custom Code` della scheda `Settings` della pagina. Kajabi non accetta tag `<script>` in quel campo.