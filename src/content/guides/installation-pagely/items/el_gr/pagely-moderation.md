Τα σχόλια ελέγχονται στη σελίδα [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) του FastComments αντί για την οθόνη `Comments` στον διαχειριστικό πίνακα του WordPress. Η σελίδα του πρόσθετου FastComments στον πίνακα του WordPress παραπέμπει σε αυτήν. Η πλήρης αναφορά βρίσκεται στον [Οδηγό εποπτείας](/guide-moderation.html).

#### Επιλογή του πόσα σχόλια ελέγχονται

Ο αριθμός των σχολίων που χρειάζονται έλεγχο εξαρτάται από τις ρυθμίσεις έγκρισης στη σελίδα [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- Το `Automatically Approve Comments` εμφανίζει τα σχόλια αμέσως μετά τη δημοσίευσή τους, εκτός αν εντοπιστούν ως spam. Με αυτή τη ρύθμιση απενεργοποιημένη, κάθε σχόλιο παραμένει κρυφό μέχρι να το εγκρίνει ένας επόπτης.
- Το `Only Auto Approve For Approved Users` απαιτεί έγκριση μόνο για το πρώτο σχόλιο ενός σχολιαστή. Αφού ένα από τα σχόλιά του εγκριθεί, τα επόμενα σχόλιά του εμφανίζονται χωρίς έλεγχο.
- Το `Only Auto Approve Verified Comments` απαιτεί έγκριση μόνο για σχόλια από σχολιαστές που δεν έχουν επιβεβαιώσει τη διεύθυνση email τους.
- Το `Automatically Un-Approve Flagged Comments` κρύβει ένα σχόλιο αφού έχει επισημανθεί από τον αριθμό των αναγνωστών που ορίζετε, ώστε οι αναγνώστες να μπορούν να αφαιρέσουν ένα σχόλιο πριν το δει ένας επόπτης.

Αυτές οι ρυθμίσεις περιγράφονται στο [How Approvals Work](/guide-moderation.html#moderation-approvals) και στο [Flagging](/guide-moderation.html#flagging).

#### Επεξεργασία της ουράς

- Οι μαζικές ενέργειες εγκρίνουν, διαγράφουν, επισημάνουν ως spam ή επισημάνουν ως ελεγμένα όλα τα επιλεγμένα σχόλια. Το `Select All` μπορεί να επεκταθεί σε κάθε σχόλιο που ταιριάζει με το τρέχον φίλτρο, όχι μόνο στα σχόλια της τρέχουσας σελίδας. Δείτε [Bulk Actions](/guide-moderation.html#bulk-actions).
- Ένας σχολιαστής μπορεί να αποκλειστεί από οποιοδήποτε από τα σχόλιά του, με βάση τη διεύθυνση email ή τη διεύθυνση IP, είτε μόνιμα είτε με shadow ban. Δείτε [Banning Users](/guide-moderation.html#banning-users).
- Η σελίδα εποπτείας διαθέτει [συντομεύσεις πληκτρολογίου](/guide-moderation.html#keyboard-shortcuts), [φίλτρα](/guide-moderation.html#filters) και [αναζήτηση](/guide-moderation.html#search).
- Οι βωμολοχίες καλύπτονται αυτόματα με μια λίστα απαγορευμένων λέξεων που μπορείτε να επεξεργαστείτε. Δείτε [Masking Profanity](/guide-moderation.html#profanity-mask).

Οι ενέργειες εποπτείας εφαρμόζονται αμέσως στους επισκέπτες που έχουν ανοιχτή τη σελίδα. Δεν χρειάζεται καθαρισμός της cache της Pagely, καθώς τα σχόλια δεν αποτελούν μέρος του αποθηκευμένου HTML.

#### Εποπτεία μέσω email

Οι διαχειριστές και οι επόπτες μπορούν να λαμβάνουν email σύνοψης καθημερινά, εβδομαδιαία ή μηνιαία. Η σύνοψη περιλαμβάνει τα τρία πιο πρόσφατα σχόλια που χρειάζονται έλεγχο. Το καθένα έχει συνδέσμους για έγκριση, επισήμανση ως spam ή άνοιγμα για απάντηση, χωρίς πρώτα σύνδεση. Η συχνότητα ορίζεται στη σελίδα [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Δείτε [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Αυτά τα email αποστέλλονται από το FastComments και δεν χρησιμοποιούν τη ρύθμιση email του ιστότοπου WordPress.

#### Εποπτεία από την ανάρτηση

Ένας επόπτης που είναι συνδεδεμένος μπορεί να δράσει πάνω σε ένα σχόλιο από το νήμα σχολίων στην ίδια την ανάρτηση: καρφίτσωμα, επεξεργασία, διαγραφή, διαγραφή και αποκλεισμό του σχολιαστή, έγκριση ή απόκρυψη, και επισήμανση ως spam ή όχι spam. Το `Close Thread` στο μενού στην κορυφή της περιοχής σχολίων σταματά τα νέα σχόλια σε αυτή την ανάρτηση. Δείτε [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Μια ανάρτηση με απενεργοποιημένο το `Allow comments` στον επεξεργαστή του WordPress εμφανίζει τα υπάρχοντα σχόλιά της ως μόνο για ανάγνωση.

#### Μοιραστείτε τη δουλειά

- Οι επόπτες προστίθενται με όνομα και διεύθυνση email στη σελίδα [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Δεν χρειάζονται λογαριασμό WordPress στον ιστότοπο Pagely. Δείτε [Adding Moderators](/guide-moderation.html#moderators-adding).
- Όταν η επιλογή SSO του πρόσθετου είναι ενεργοποιημένη, οι χρήστες του WordPress συνδέονται στο widget σχολίων με τον λογαριασμό τους στο WordPress. Προσθέστε τους διαχειριστές σας στο WordPress στο [Users & Administrators](https://fastcomments.com/auth/my-account/users) και τους επόπτές σας στους Comment Moderators με τις ίδιες διευθύνσεις email.
- Η σελίδα των εποπτών εμφανίζει, για κάθε επόπτη, τον αριθμό των σχολίων που εγκρίθηκαν, ελέγχθηκαν, διαγράφηκαν, επεξεργάστηκαν και επισημάνθηκαν ως spam, καθώς και τον αριθμό των χρηστών που αποκλείστηκαν. Δείτε [Moderator Stats](/guide-moderation.html#moderator-stats).
- Οι [Ομάδες εποπτείας](/guide-moderation.html#moderation-groups) περιορίζουν ποια σχόλια βλέπει ένας επόπτης.

#### Αυτοματοποιημένη και διαχειριζόμενη εποπτεία

Οι [AI Agents](/guide-ai-agents.html) ανταποκρίνονται σε γεγονότα όπως ένα νέο σχόλιο ή η επίτευξη ορίου επισήμανσης και μπορούν να επισημάνουν spam, να αποκλείσουν χρήστες και να γράψουν απαντήσεις. Κάθε agent ξεκινά σε λειτουργία δοκιμής (dry run), κατά την οποία καταγράφει τις ενέργειες που θα έκανε χωρίς να τις εκτελεί.

Το [Human Moderation Services](/guide-moderation.html#human-moderation-services) είναι η εποπτεία της ουράς σας από επόπτες του FastComments βάσει των οδηγιών σας.