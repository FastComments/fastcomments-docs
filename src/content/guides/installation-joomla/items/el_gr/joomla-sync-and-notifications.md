Η καρτέλα **Sync and Notifications** του plugin διατηρεί το FastComments ενημερωμένο με τα άρθρα σας και ειδοποιεί τους συγγραφείς μέσω email για νέα σχόλια. Και οι δύο λειτουργίες απαιτούν το API Secret.

<div class="screenshot white-bg">
    <div class="title">Ρυθμίσεις Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Ρυθμίσεις Sync and Notifications" />
</div>

## Συγχρονισμός σελίδων

Με το **Sync Pages** ενεργό (η προεπιλογή), η αποθήκευση ενός άρθρου ενημερώνει τον τίτλο και το URL του στο FastComments, ώστε το dashboard συντονισμού και τα modules Recent Discussions και Top Pages να εμφανίζουν τον τρέχοντα τίτλο. Η διαγραφή ενός άρθρου, αδειάζοντάς το από τον κάδο απορριμμάτων, διαγράφει τα σχόλιά του στο FastComments. Ένα thread που χρησιμοποιεί ακόμα άλλο άρθρο μέσω ενός Thread Identifier δεν διαγράφεται.

## Emails συγγραφέων

Με το **Email Authors** ενεργό, το plugin στέλνει email στον συγγραφέα ενός άρθρου όταν εγκρίνεται ένα νέο σχόλιο στο άρθρο. Χρησιμοποιεί τις ρυθμίσεις email του Joomla. Το plugin λαμβάνει τα σχόλια μέσω ενός webhook του FastComments:

1. Στον λογαριασμό σας στο FastComments, μεταβείτε στο [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Προσθέστε ένα webhook για νέα και ενημερωμένα σχόλια με αυτό το URL, αντικαθιστώντας το `example.com` με τη διεύθυνση του ιστότοπού σας:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Το plugin επαληθεύει την υπογραφή HMAC κάθε αιτήματος με το API Secret σας και απορρίπτει υπογεγραμμένα αιτήματα με HTTP 403.

Κάθε σχόλιο στέλνει το πολύ ένα email. Ένα σχόλιο που κρατείται για συντονισμό στέλνει το email του όταν εγκρίνεται, εφόσον αυτό συμβεί εντός μίας ημέρας από τη δημοσίευσή του. Τα spam και τα σχόλια του συγγραφέα του άρθρου δεν στέλνουν email.