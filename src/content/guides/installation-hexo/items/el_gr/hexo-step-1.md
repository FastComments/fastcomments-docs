Το Hexo φορτώνει κάθε αρχείο JavaScript στον φάκελο `scripts` του ιστότοπου κατά την αρχικοποίηση.

Στον ριζικό φάκελο του ιστότοπου Hexo σας (τον φάκελο που περιέχει το `_config.yml`), δημιουργήστε έναν φάκελο με όνομα `scripts` αν δεν υπάρχει. Μέσα σε αυτόν, δημιουργήστε ένα αρχείο με όνομα `fastcomments.js`:

[inline-code-attrs-start title = 'Τοποθεσία αρχείου'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Χρησιμοποιήστε τον φάκελο `scripts` του ιστότοπου, όχι έναν φάκελο μέσα στο theme, ώστε το αρχείο να διατηρηθεί όταν το theme ενημερωθεί ή αντικατασταθεί.