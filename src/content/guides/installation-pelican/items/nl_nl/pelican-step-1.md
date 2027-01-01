In de hoofdmap van je project (de map die `pelicanconf.py` bevat), maak je een map aan met de naam `theme_overrides`. Maak daarin een bestand aan met de naam `article.html`:

[inline-code-attrs-start title = 'Bestandslocaties'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Voeg de map toe aan `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

De waarde moet een lijst zijn. Pelican doorzoekt de opgegeven mappen eerst naar templates voordat het de `templates` map van het thema doorzoekt.

Een relatief pad wordt opgelost vanaf de map waarin het `pelican` commando wordt uitgevoerd, dus voer het commando uit vanuit de hoofdmap van het project.