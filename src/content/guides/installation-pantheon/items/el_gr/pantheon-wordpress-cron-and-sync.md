Το plugin αντιγράφει τα σχόλια από το FastComments πίσω στη βάση δεδομένων του WordPress με ένα γεγονός WP-Cron, το `fastcomments_cron_hook`. Το αντίγραφο διατηρείται για αντίγραφα ασφαλείας και για plugins που διαβάζουν τα σχόλια του WordPress. Τα σχόλια εμφανίζονται στους επισκέπτες από το FastComments, επομένως το πρόγραμμα συγχρονισμού δεν επηρεάζει αυτό που βλέπουν οι επισκέπτες.

#### Διάστημα Συγχρονισμού

Επιλέξτε πόσο συχνά εκτελείται ο συγχρονισμός με τη ρύθμιση `Sync Interval` στη σελίδα `Advanced Settings` του plugin:

- Κάθε 24 ώρες (προεπιλογή)
- Κάθε ώρα
- Κάθε 15 λεπτά
- Κάθε 5 λεπτά

#### Πώς το Pantheon Εκτελεί το WP-Cron

Το WordPress upstream του Pantheon απενεργοποιεί το WP-Cron στα αιτήματα σελίδων. Το Pantheon Cron εκτελεί `wp cron event run --due-now` μία φορά την ώρα σε κάθε περιβάλλον. Δεν εκτελείται σε περιβάλλοντα που είναι αδρανή και έχουν τερματιστεί, και μια εκτέλεση cron μπορεί να διαρκέσει το πολύ 180 δευτερόλεπτα ([Τεκμηρίωση Pantheon: Cron για WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Τα διαστήματα `Every 24 hours` και `Every hour` εκτελούνται σύμφωνα με το πρόγραμμα με το Pantheon Cron. Τα διαστήματα `Every 15 minutes` και `Every 5 minutes` εκτελούνται το πολύ μία φορά την ώρα, εκτός αν μια εξωτερική υπηρεσία καλεί το cron του ιστότοπου. Για να εκτελείται το cron πιο συχνά, η τεκμηρίωση του Pantheon περιγράφει την απενεργοποίηση του WP-Cron στο `wp-config.php` πάνω από το `require_once` για το `wp-config-pantheon.php`, και την κλήση του `https://example.com/wp-cron.php?doing_wp_cron` από μια εξωτερική υπηρεσία cron, για παράδειγμα κάθε 15 λεπτά.

Στο WordPress Multisite, το Pantheon Cron είναι απενεργοποιημένο από προεπιλογή και το τυπικό WP-Cron εκτελείται στα αιτήματα σελίδων.

#### Αρχική Μεταφόρτωση Σχολίων

Κατά τη διάρκεια της εγκατάστασης, το plugin μεταφορτώνει τα υπάρχοντα σχόλια του WordPress στο FastComments όσο η σελίδα εγκατάστασης είναι ανοιχτή. Αν η σελίδα εγκατάστασης κλείσει πριν ολοκληρωθεί η μεταφόρτωση, η μεταφόρτωση συνεχίζεται μέσω μεμονωμένων γεγονότων WP-Cron, τα οποία στο Pantheon εκτελούνται με το Pantheon Cron μία φορά την ώρα. Κρατήστε τη σελίδα εγκατάστασης ανοιχτή μέχρι να ολοκληρωθεί η μεταφόρτωση.

#### Εκτέλεση του Συγχρονισμού Χειροκίνητα

Ο συγχρονισμός μπορεί να ξεκινήσει ανά πάσα στιγμή από τον πίνακα ελέγχου του plugin με το `Manually Sync`, όπως περιγράφεται στον [οδηγό WordPress](/guide-installation-wordpress.html). Με το Terminus, εκτελέστε τα εκκρεμή γεγονότα WP-Cron ενός περιβάλλοντος:

[inline-code-attrs-start title = 'Εκτέλεση Εκκρεμών Γεγονότων Cron με Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]