[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Ορίστε το *jumpToId* στο id ενός σχολίου για να γίνει κύλιση σε αυτό το σχόλιο όταν φορτώνει το widget. Το widget φορτώνει τη σελίδα στην οποία βρίσκεται το σχόλιο και αναπτύσσει τις απαντήσεις πάνω από αυτό, αν είναι συμπτυγμένες.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Κύλιση σε ένα Σχόλιο'; code-example-end]

Για να ανοίξετε επίσης το πλαίσιο απάντησης αυτού του σχολίου και να τοποθετηθεί εκεί ο κέρσορας, ορίστε το *openReply* σε true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Άνοιγμα του Πλαισίου Απάντησης ενός Σχολίου'; code-example-end]

Το *openReply* δεν έχει καμία επίδραση χωρίς το *jumpToId*. Το πλαίσιο απάντησης δεν ανοίγει αν δεν είναι δυνατή η απάντηση στο σχόλιο, για παράδειγμα όταν το σχόλιο είναι κλειδωμένο, το νήμα έχει κλείσει ή το widget είναι σε λειτουργία μόνο για ανάγνωση.