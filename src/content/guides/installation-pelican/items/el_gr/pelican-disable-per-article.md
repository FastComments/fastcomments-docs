Το Pelican καθιστά διαθέσιμα προσαρμοσμένα μεταδεδομένα στα templates. Το template σε αυτόν τον οδηγό διαβάζει ένα πεδίο μεταδεδομένων με όνομα `comments` και παραλείπει το widget όταν η τιμή του είναι `false`.

Σε ένα άρθρο Markdown, προσθέστε το πεδίο στα μεταδεδομένα στην κορυφή του αρχείου:

[inline-code-attrs-start title = 'Άρθρο Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Σε ένα άρθρο reStructuredText, χρησιμοποιήστε τη σύνταξη λίστας πεδίων:

[inline-code-attrs-start title = 'Άρθρο reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Η απενεργοποίηση των σχολίων αφαιρεί το widget από το άρθρο. Τα υπάρχοντα σχόλια δεν διαγράφονται και εμφανίζονται ξανά εάν το πεδίο αφαιρεθεί.

Για να απενεργοποιήσετε τα σχόλια από προεπιλογή, ορίστε το πεδίο στο `DEFAULT_METADATA` στο `pelicanconf.py` και προσθέστε `Comments: true` σε κάθε άρθρο που πρέπει να έχει σχόλια:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]