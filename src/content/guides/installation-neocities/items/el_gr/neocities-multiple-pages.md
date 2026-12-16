Ο ίδιος κώδικας μπορεί να επικολληθεί αναλλοίωτος σε κάθε σελίδα που χρειάζεται σχόλια. Κάθε σελίδα αποκτά το δικό της νήμα σχολίων, το οποίο ταυτοποιείται από τη διεύθυνση της σελίδας.

Το Neocities σερβίρει ένα αρχείο HTML χωρίς την επέκταση `.html` και ανακατευθύνει το `/about.html` στο `/about`. Μια σελίδα έχει επομένως μία διεύθυνση και ένα νήμα.

Το Neocities δεν διαθέτει πρότυπα σελίδων, οπότε ο κώδικας προστίθεται ξεχωριστά σε κάθε αρχείο HTML. Ένας ιστότοπος που δημιουργείται με static site generator και ανεβαίνει στο Neocities μπορεί να τοποθετήσει τον κώδικα μία φορά στο αρχείο layout του generator.

## Διατήρηση Νήματος Όταν Μετονομάζεται ένα Αρχείο

Η μετονομασία ή η μετακίνηση ενός αρχείου αλλάζει τη διεύθυνση της σελίδας. Η σελίδα τότε εμφανίζει ένα νέο, κενό νήμα, και τα υπάρχοντα σχόλια παραμένουν συνδεδεμένα με την παλιά διεύθυνση.

Για να παραμείνουν τα σχόλια συνδεδεμένα με μια σελίδα ανεξάρτητα από το όνομα του αρχείου της, ορίστε ένα σταθερό `urlId`:

[inline-code-attrs-start title = 'Κώδικας FastComments για Neocities με Σταθερό urlId'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Χρησιμοποιήστε ένα διαφορετικό `urlId` σε κάθε σελίδα. Σελίδες που χρησιμοποιούν το ίδιο `urlId` εμφανίζουν το ίδιο νήμα. Δείτε [Πώς τα Σχόλια Συνδέονται με Σελίδες και Άρθρα](/guide-customizations-and-configuration.html#url-id) για λεπτομέρειες.