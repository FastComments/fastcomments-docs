Το guestbook είναι μια σελίδα με ένα μοναδικό νήμα σχολίων που υπογράφουν οι επισκέπτες. Στο Neocities είναι ένα ξεχωριστό αρχείο HTML που περιέχει το widget του FastComments.

1. Στο [Dashboard](https://neocities.org/dashboard) του Neocities, κάντε κλικ στο `New File`.
2. Πληκτρολογήστε `guestbook.html` και κάντε κλικ στο `Create`.
3. Τοποθετήστε τον δείκτη πάνω από το `guestbook.html` και κάντε κλικ στο `Edit`.
4. Αντικαταστήστε τα περιεχόμενα του αρχείου με την παρακάτω σελίδα.
5. Κάντε κλικ στο `Save`.

[inline-code-attrs-start title = 'Σελίδα Guestbook του Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

Η σελίδα δημοσιεύεται στη διεύθυνση `/guestbook` του ιστότοπου. Συνδέστε την από τις υπόλοιπες σελίδες, για παράδειγμα με `<a href="/guestbook">Guestbook</a>`.

Ο κώδικας ορίζει τρεις επιλογές:

- Το `urlId: 'guestbook'` δίνει στο νήμα ένα σταθερό αναγνωριστικό. Οι εγγραφές παραμένουν συνδεδεμένες με το guestbook αν το αρχείο μετονομαστεί ή μετακινηθεί.
- Το `defaultSortDirection: 'NF'` εμφανίζει πρώτα τις νεότερες εγγραφές.
- Το `showLiveRightAway: true` προσθέτει τις νέες εγγραφές στη σελίδα καθώς οι επισκέπτες υπογράφουν. Χωρίς αυτό, οι νέες εγγραφές κρατούνται πίσω από ένα κουμπί όπως "Show 2 New Comments". Δείτε το [Show Live Comments Right Away](/guide-customizations-and-configuration.html#show-live-right-away).

Για να προσθέσετε το guestbook σε υπάρχουσα σελίδα, επικολλήστε μόνο το `<div>` και τις δύο ετικέτες `<script>` σε αυτή τη σελίδα.

Οι εγγραφές διαχειρίζονται από τη σελίδα [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) του dashboard του FastComments. Για να κρατούνται οι νέες εγγραφές μέχρι να εγκριθούν, δείτε το [How Approvals Work](/guide-moderation.html#moderation-approvals).

Η σελίδα [Modern Guestbook](https://fastcomments.com/modern-guestbook) περιγράφει τι προσφέρει ένα guestbook του FastComments και εμφανίζει τον ίδιο κώδικα για άλλες πλατφόρμες ιστότοπων.