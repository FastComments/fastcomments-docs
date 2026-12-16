Το Neocities στέλνει μια κεφαλίδα `Content-Security-Policy` με κάθε σελίδα. Η κεφαλίδα περιορίζει ποιους εξωτερικούς πόρους μπορεί να φορτώσει και να επικοινωνήσει μια σελίδα.

Μέχρι τις 31 Οκτωβρίου 2026, η πολιτική για τους δωρεάν λογαριασμούς απαγόρευε στα scripts να ζητούν δεδομένα από άλλες ιστοσελίδες και απαγόρευε στις φόρμες να υποβάλλουν δεδομένα σε άλλες ιστοσελίδες. Τα widgets σχολίων που εξαρτώνταν από κάποιο από αυτά δεν λειτουργούσαν στους δωρεάν λογαριασμούς.

Από αυτή την ημερομηνία, οι δωρεάν λογαριασμοί χρησιμοποιούν μια πιο χαλαρή πολιτική:

[inline-code-attrs-start title = 'Content-Security-Policy του Neocities για δωρεάν λογαριασμούς'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Ο κώδικας του FastComments φορτώνει ένα script από το `cdn.fastcomments.com` και εμφανίζει την ενότητα σχολίων σε ένα iframe που σερβίρεται από το `fastcomments.com`. Αυτή η πολιτική επιτρέπει και τα δύο. Δεν απαιτείται πρόγραμμα Supporter ούτε καμία αλλαγή στον ιστότοπο.

Αν η ενότητα σχολίων δεν εμφανίζεται, ανοίξτε την κονσόλα προγραμματιστή του browser στη σελίδα και ελέγξτε για μηνύματα που αναφέρουν το `Content-Security-Policy`.