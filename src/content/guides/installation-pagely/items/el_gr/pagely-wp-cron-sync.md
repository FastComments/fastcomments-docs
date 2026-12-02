Το plugin αντιγράφει νέα σχόλια, επεξεργασίες και διαγραφές από το FastComments στη βάση δεδομένων του WordPress μέσω ενός γεγονότος WP-Cron, του `fastcomments_cron_hook`. Το διάστημα ορίζεται με το `Sync Interval` στις `Advanced Settings` της σελίδας του plugin FastComments: κάθε 24 ώρες (η προεπιλογή), κάθε ώρα, κάθε 15 λεπτά ή κάθε 5 λεπτά. Μια μεγάλη αρχική εισαγωγή σχολίων συνεχίζεται επίσης στο παρασκήνιο μέσω μοναδικών γεγονότων WP-Cron.

#### Πώς το Pagely Εκτελεί το WP-Cron

Στο Pagely, το WP-Cron δεν εκτελείται κατά τη φόρτωση σελίδων. Ένα cron σε επίπεδο διακομιστή εκτελεί τις προγραμματισμένες εργασίες του WordPress κάθε τρία λεπτά από προεπιλογή στα πλάνα VPS, και το διάστημα μπορεί να προσαρμοστεί ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Ο συγχρονισμός του FastComments εκτελείται σύμφωνα με το πρόγραμμα ανεξάρτητα από το αν οι σελίδες σερβίρονται από την cache, έως περίπου τρία λεπτά μετά την προγραμματισμένη ώρα του. Δεν απαιτείται καμία αλλαγή ρυθμίσεων.

Ο πίνακας ελέγχου του WordPress μπορεί να εμφανίσει μια ειδοποίηση ότι το `DISABLE_WP_CRON` έχει οριστεί σε true και ότι οι προγραμματισμένες εργασίες δεν εκτελούνται. Το Pagely τεκμηριώνει αυτή την ειδοποίηση ως αναμενόμενη συμπεριφορά: οι προγραμματισμένες εργασίες εκτελούνται από το cron του διακομιστή αντί αυτού ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Έλεγχος του Γεγονότος Συγχρονισμού

Μέσω SSH, καταγράψτε το γεγονός συγχρονισμού και την επόμενη ώρα εκτέλεσής του με το WP-CLI, ή εκτελέστε το αμέσως:

[inline-code-attrs-start title = 'Έλεγχος του Γεγονότος Συγχρονισμού FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Ένας συγχρονισμός μπορεί επίσης να ξεκινήσει από τη σελίδα του plugin FastComments με το `Manually Sync`.