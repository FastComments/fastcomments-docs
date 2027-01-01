Στον ριζικό φάκελο του project σας (τον φάκελο που περιέχει το `pelicanconf.py`), δημιουργήστε έναν φάκελο με όνομα `theme_overrides`. Μέσα σε αυτόν, δημιουργήστε ένα αρχείο με όνομα `article.html`:

[inline-code-attrs-start title = 'Τοποθεσίες αρχείων'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Προσθέστε τον φάκελο στο `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Η τιμή πρέπει να είναι μια λίστα. Το Pelican αναζητά templates στους καταγεγραμμένους φακέλους πριν αναζητήσει στον φάκελο `templates` του theme.

Μια σχετική διαδρομή επιλύεται από τον φάκελο στον οποίο εκτελείται η εντολή `pelican`, οπότε εκτελέστε την εντολή από τον ριζικό φάκελο του project.