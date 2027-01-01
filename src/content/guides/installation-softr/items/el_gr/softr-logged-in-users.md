Τα snippets σε αυτόν τον οδηγό δεν συνδέουν το FastComments με λογαριασμούς χρηστών του Softr. Οι επισκέπτες που είναι συνδεδεμένοι στην εφαρμογή Softr δεν συνδέονται αυτόματα στο FastComments.

Το Softr τεκμηριώνει ένα αντικείμενο `window.logged_in_user` για προσαρμοσμένο κώδικα, με τις ιδιότητες `softr_user_email` και `softr_user_full_name`. Αυτές οι τιμές διαβάζονται στον browser και δεν αποτελούν απόδειξη της ταυτότητας του επισκέπτη.

Η ασφαλής σύνδεση λογαριασμών χρηστών απαιτεί single sign-on (SSO) με ένα payload που υπογράφεται σε διακομιστή. Δείτε την [Τεκμηρίωση SSO](/guide-customizations-and-configuration.html#sso).

Μην τοποθετείτε ένα FastComments API secret σε ένα μπλοκ Custom Code. Ο κώδικας στο μπλοκ αποστέλλεται στον browser κάθε επισκέπτη της σελίδας.