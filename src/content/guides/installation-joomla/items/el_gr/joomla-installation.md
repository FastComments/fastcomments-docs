Η επέκταση FastComments για το Joomla προσθέτει σχόλια σε πραγματικό χρόνο, live chat, collab chat και image chat στα άρθρα του Joomla. Λειτουργεί με Joomla 4.4, 5 και 6. Για ιστότοπους Joomla 3, συμπεριλαμβανομένων σχολίων σε στοιχεία K2, δείτε το [Joomla 3 and K2](#joomla-3-and-k2).

Η επέκταση είναι ένα ενιαίο πακέτο που εγκαθιστά:

- **Content - FastComments**, ένα plugin που προσθέτει το widget σχολίων στα άρθρα και μετρητές σχολίων στις λίστες άρθρων
- **FastComments - Widget**, μια ενότητα που τοποθετεί σχόλια, live chat, collab chat ή image chat σε οποιαδήποτε σελίδα
- τις ενότητες **FastComments - Recent Comments**, **Recent Discussions** και **Top Pages**
- μια κοινόχρηστη βιβλιοθήκη που χρησιμοποιούν το plugin και οι ενότητες

<div class="screenshot white-bg">
    <div class="title">Σχόλια κάτω από ένα άρθρο Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Σχόλια κάτω από ένα άρθρο Joomla" />
</div>

## Εγκατάσταση του πακέτου

1. Κατεβάστε το `pkg_fastcomments-<version>.zip` από την [τελευταία έκδοση](https://github.com/FastComments/fastcomments-joomla/releases/latest). Χρησιμοποιήστε το ZIP του πακέτου, όχι τα αρχεία "Source code", τα οποία δεν είναι εγκαταστάσιμα.
2. Στον διαχειριστή του Joomla, μεταβείτε στο `System > Install > Extensions`.
3. Στην καρτέλα `Upload Package File`, σύρετε το ZIP.

Ο εγκαταστάτης ελέγχει τις εκδόσεις του Joomla και της PHP, εγκαθιστά όλα τα μέρη του πακέτου και ενεργοποιεί το plugin. Το μήνυμα επιβεβαίωσης περιέχει σύνδεσμο προς τις ρυθμίσεις του plugin.

## Ενημερώσεις

Το πακέτο καταχωρεί τον διακομιστή ενημερώσεων του FastComments. Οι νέες εκδόσεις εμφανίζονται στο `System > Update > Extensions` και εγκαθίστανται όπως κάθε άλλη ενημέρωση του Joomla. Οι ρυθμίσεις διατηρούνται μεταξύ των ενημερώσεων.

<sup>Σημείωση!</sup> Η επέκταση εξαρτάται μόνο από τον πυρήνα του Joomla. Δεν υπάρχουν άλλες επεκτάσεις ή βιβλιοθήκες προς εγκατάσταση.