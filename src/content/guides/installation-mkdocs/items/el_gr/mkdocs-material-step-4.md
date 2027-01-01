Το πρότυπο από το Βήμα 2 εμφανίζει το widget στις σελίδες όπου η ιδιότητα `comments` είναι `true`.

#### Μία Σελίδα

Προσθέστε `comments: true` στο front matter στην κορυφή του αρχείου Markdown της σελίδας:

[inline-code-attrs-start title = 'Front Matter Σελίδας'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Όλες οι Σελίδες σε έναν Φάκελο

Το πρόσθετο meta εφαρμόζει front matter σε κάθε σελίδα ενός φακέλου και των υποφακέλων του. Περιλαμβάνεται στο Material for MkDocs 9.6.0 και μεταγενέστερες εκδόσεις. Ενεργοποιήστε το στο `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

Το MkDocs ενεργοποιεί το πρόσθετο `search` από προεπιλογή μόνο όταν η ρύθμιση `plugins` απουσιάζει, οπότε αναφέρετε το `search` ρητά για να διατηρήσετε τη γραμμή αναζήτησης.

Δημιουργήστε ένα αρχείο με όνομα `.meta.yml` στον φάκελο, για παράδειγμα `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Για να απενεργοποιήσετε τα σχόλια για μία σελίδα στον φάκελο, ορίστε `comments: false` στο front matter αυτής της σελίδας.

#### Όλες οι Σελίδες

Για να εμφανίζονται σχόλια σε κάθε σελίδα χωρίς το πρόσθετο meta, αντικαταστήστε την πρώτη γραμμή του `overrides/partials/comments.html` με τα εξής:

[inline-code-attrs-start title = 'Συνθήκη για Όλες τις Σελίδες'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Οι σελίδες που ορίζουν `comments: false` στο front matter τους δεν εμφανίζουν το widget. Οι σελίδες καταχώρισης άρθρων που δημιουργούνται από το πρόσθετο blog χρησιμοποιούν ένα πρότυπο που δεν περιλαμβάνει το partial των σχολίων, οπότε το widget εμφανίζεται στα άρθρα του blog και όχι στις καταχωρίσεις.

#### Προεπισκόπηση του Ιστότοπου

Ξεκινήστε τον τοπικό διακομιστή με `mkdocs serve` και ανοίξτε μια σελίδα με ενεργοποιημένα τα σχόλια. Το widget εμφανίζεται κάτω από το περιεχόμενο της σελίδας.

Η τοπική προεπισκόπηση και ο δημοσιευμένος ιστότοπος χρησιμοποιούν το ίδιο `urlId` για μια σελίδα, οπότε τα σχόλια που δημοσιεύονται στην προεπισκόπηση προστίθενται στο νήμα της δημοσιευμένης σελίδας.