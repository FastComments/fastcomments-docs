- Joomla 4.4 ή νεότερη έκδοση, συμπεριλαμβανομένων των Joomla 5 και 6
- PHP 7.4 ή νεότερη στο Joomla 4.4, και PHP 8.1 ή νεότερη στο Joomla 5 και 6, όπως απαιτεί το ίδιο το Joomla
- Ένας λογαριασμός [FastComments](https://fastcomments.com). Το ασφαλές SSO, ο συγχρονισμός σελίδων και τα emails συγγραφέων απαιτούν επίσης το API Secret σας.

Για Joomla 3.9 και 3.10, χρησιμοποιήστε αντ' αυτού το [πακέτο Joomla 3](#joomla-3-and-k2).

Η επέκταση εξαρτάται μόνο από τον πυρήνα του Joomla. Τα scripts φορτώνονται μέσω του Web Asset Manager του Joomla χωρίς inline scripts, ώστε το widget να λειτουργεί υπό αυστηρή Content Security Policy.

Ένα `<noscript>` fallback εμφανίζει σχόλια που αποδίδονται από τον διακομιστή σε επισκέπτες και crawlers χωρίς JavaScript.