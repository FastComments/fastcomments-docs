Στον ριζικό φάκελο του project σας (τον φάκελο που περιέχει το `mkdocs.yml`), δημιουργήστε τους παρακάτω φακέλους και κενά αρχεία:

[inline-code-attrs-start title = 'Τοποθεσίες αρχείων'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Προσθέστε τις παρακάτω ρυθμίσεις στο `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Συγχωνεύστε αυτές τις ρυθμίσεις με αυτές που υπάρχουν ήδη στο αρχείο. Αν το `custom_dir` έχει ήδη οριστεί, χρησιμοποιήστε τον υπάρχοντα φάκελο αντί για το `overrides`.

- Το `site_url` είναι η διεύθυνση στην οποία δημοσιεύεται ο ιστότοπος. Το MkDocs το χρησιμοποιεί για να δημιουργήσει το πλήρες URL κάθε σελίδας, το οποίο το FastComments χρησιμοποιεί για συνδέσμους στα email ειδοποιήσεων και στη σελίδα διαχείρισης. Η άμεση φόρτωση (`navigation.instant`) το απαιτεί επίσης.
- Το `custom_dir` είναι ο φάκελος που περιέχει τις προσαρμογές των προτύπων. Τα αρχεία σε αυτόν αντικαθιστούν τα αρχεία του theme με το ίδιο μονοπάτι.
- Τα μονοπάτια του `extra_javascript` είναι σχετικά με τον φάκελο `docs`.