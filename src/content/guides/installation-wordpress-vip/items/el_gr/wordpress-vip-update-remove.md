#### Ενημέρωση

Το πρόσθετο ενημερώνεται αντικαθιστώντας τον κατάλογό του στο repository. Σε ένα νέο branch:

[inline-code-attrs-start title = 'Ενημέρωση του πρόσθετου FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Σπρώξτε το branch και ανοίξτε pull requests όπως στην πρώτη εγκατάσταση. Το πρόσθετο ανιχνεύει τη νέα έκδοση στο πρώτο αίτημα WordPress μετά την ανάπτυξη και ενημερώνει τους πίνακες της βάσης δεδομένων του, αν χρειάζεται. Η σύνδεση με το FastComments και οι ρυθμίσεις του πρόσθετου διατηρούνται.

Ο πίνακας `Plugins` του VIP Dashboard εμφανίζει τις διαθέσιμες ενημερώσεις για τα αναπτυγμένα πρόσθετα ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Αφαίρεση

Η απενεργοποίηση του πρόσθετου αφαιρεί το token σύνδεσης από τη βάση δεδομένων του WordPress και ακυρώνει το προγραμματισμένο συμβάν συγχρονισμού. Αυτός ο κώδικας εκτελείται μόνο όταν το πρόσθετο απενεργοποιείται από την οθόνη `Plugins`. Η αφαίρεση της γραμμής από το `plugin-loader.php` δεν την εκτελεί, και το token καθώς και το προγραμματισμένο συμβάν παραμένουν στη βάση δεδομένων.

Για να αφαιρέσετε ένα πρόσθετο που ενεργοποιήθηκε μέσω κώδικα:

1. Αφαιρέστε τη γραμμή `wpcom_vip_load_plugin()` από το `/client-mu-plugins/plugin-loader.php` και κάντε ανάπτυξη. Διατηρήστε τον κατάλογο `plugins/fastcomments`.
2. Στην οθόνη `Plugins`, κάντε κλικ στο `Activate` κάτω από το FastComments αν το πρόσθετο είναι ανενεργό, και στη συνέχεια κάντε κλικ στο `Deactivate`.
3. Διαγράψτε τον κατάλογο `plugins/fastcomments` από το repository και κάντε ανάπτυξη.

Τα σχόλια που είχαν συγχρονιστεί στο WordPress παραμένουν στη βάση δεδομένων του WordPress, και η ενότητα σχολίων του theme εμφανίζεται ξανά. Τα σχόλια στον λογαριασμό σας στο FastComments δεν διαγράφονται. Για να αντιγράψετε πρώτα τα πρόσφατα σχόλια στο WordPress, εκτελέστε το `Manually Sync` πριν αφαιρέσετε το πρόσθετο.