Les pages du site et les landing pages Kajabi prennent en charge un bloc Custom Code. Kajabi exécute le JavaScript dans ce bloc lorsqu'il est enveloppé dans des balises `<script>`, ce que le snippet FastComments inclut.

1. Depuis le Dashboard, ouvrez l'onglet `Website` et ouvrez la page dans l'éditeur de pages. Les landing pages sont listées sous `Website` > `Landing Pages`.
2. Ouvrez la section où les commentaires doivent apparaître et cliquez sur `Add block`.
3. Sélectionnez `Custom Code`.
4. Collez le code suivant dans le champ `Code`.
5. Enregistrez la page.

[code-example-start config = {}; title = 'Code des commentaires pour les pages Kajabi'; isFunctional = false; code-example-end]

Chaque page reçoit son propre fil de commentaires, identifié par l'adresse de la page.

Ne collez pas le snippet dans la zone `Custom Code` de l'onglet `Settings` de la page. Kajabi n'accepte pas les balises `<script>` dans ce champ.