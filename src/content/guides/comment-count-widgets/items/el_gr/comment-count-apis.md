Υπάρχουν μερικά endpoints για τη λήψη των μετρήσεων, ανάλογα με το τι θέλετε και αν θέλετε να τις λάβετε από browser, server ή μέσω του
API SDK.

## Δημόσιες Μετρήσεις Σχολίων

Μπορείτε να λάβετε τις δημόσιες μετρήσεις σχολίων χρησιμοποιώντας τα widgets παραπάνω ή τα APIs που χρησιμοποιούν. Αυτά τα APIs παραμένουν αμετάβλητα από το 2019 και
δεν θα αλλάξουν ποτέ.

[inline-code-attrs-start title = 'Endpoint Μεμονωμένης Μέτρησης'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Αυτό θα επιστρέψει μια δομή όπως:

[inline-code-attrs-start title = 'Απάντηση Endpoint Μεμονωμένης Μέτρησης'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

Η ιδιότητα `postfix` περιλαμβάνεται πάντα. 

[inline-code-attrs-start title = 'Endpoint Μαζικής Μέτρησης'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Αυτό θα επιστρέψει μια δομή όπως:

[inline-code-attrs-start title = 'Απάντηση Endpoint Μαζικής Μέτρησης'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

Το αντικείμενο `counts` συμπληρώνεται μόνο για σελίδες που έχουν μετρήσεις, οπότε θεωρήστε ένα `urlId` που λείπει από το `counts` ως μηδενικά σχόλια. Κάθε κλειδί στο `counts` είναι το `urlId` ακριβώς όπως το στείλατε. Ο χάρτης `translations` είναι πάντα παρών καθώς χρησιμοποιείται για το widget.

Μπορείτε να ζητήσετε έως 2.000 `urlIds` ανά κλήση. Κλήσεις με περισσότερα επιστρέφουν `422` με τον κωδικό `too-many-ids`. Για να λάβετε μετρήσεις για περισσότερες σελίδες, μοιράστε τις σε πολλές κλήσεις.

Το bulk endpoint είναι ο καλύτερος τρόπος εμφάνισης μετρήσεων για μια λίστα σελίδων, όπως ένα ευρετήριο άρθρων ή μια σελίδα κατηγορίας. Μία κλήση καλύπτει ολόκληρη τη λίστα, από τον browser ή από τον server σας. Δεν απαιτείται κλειδί API.

### Credits

Κάθε κλήση στα δημόσια endpoints μετρήσεων χρησιμοποιεί ένα Small Widget Credit και κανένα API credit. Μια μαζική κλήση χρησιμοποιεί ένα credit ανεξάρτητα από το πόσες `urlIds` περιλαμβάνει, οπότε η λήψη μετρήσεων για μια λίστα 50 άρθρων σε μία μαζική κλήση κοστίζει 1 credit αντί για 50.

### Συμπεριφορά Δημόσιων Endpoints / Caching

Τα δημόσια endpoints διαθέτουν μηχανισμό caching 60 δευτερολέπτων για την αντιμετώπιση αιχμών επισκεψιμότητας. Εσωτερικά πρόκειται για LRU cache στη μνήμη ανά thread στον server,
οπότε ενδέχεται να δείτε τις μετρήσεις να αλλάζουν ελαφρώς (να ανεβαίνουν και μετά να κατεβαίνουν προσωρινά) όταν οι χρήστες αφήνουν πολλά σχόλια.

Τα δημόσια endpoints επιστρέφουν πάντα τη *συνολική* μέτρηση σχολίων, όχι τη μέτρηση των ριζικών σχολίων. 

### APIs / SDK Επικαιρότητας Server

Ο τρόπος λήψης σχολίων από τον server σας είναι να καλέσετε το [Pages API](/guide-api.html#page-structure) και να λάβετε το αντικείμενο της σελίδας, το οποίο περιέχει τη συνολική μέτρηση σχολίων
και τη μέτρηση των ριζικών σχολίων. Παρέχουμε SDKs που σας επιτρέπουν να καλέσετε αυτό το API χωρίς να κατασκευάσετε χειροκίνητα το αίτημα API, και παρέχουν τυποποιημένες τιμές επιστροφής.

Το `GET /api/v1/pages/by-url-id` επιστρέφει μία σελίδα. Το `GET /api/v1/pages` επιστρέφει κάθε σελίδα του λογαριασμού σας σε μία απάντηση, χωρίς σελιδοποίηση, οπότε σε έναν ιστότοπο με
πολλές σελίδες προορίζεται για περιστασιακό πλήρη συγχρονισμό, όχι για την εμφάνιση μετρήσεων. Για να εμφανίσετε μετρήσεις για πολλές σελίδες ταυτόχρονα, χρησιμοποιήστε το bulk endpoint παραπάνω.