Όταν πολλαπλές ενότητες μοιράζονται ένα πρότυπο διάταξης (layout), το widget μπορεί να προστεθεί στη διάταξη μία φορά αντί για κάθε πρότυπο καταχώρησης. Η διάταξη αποδίδεται επίσης για πρότυπα που δεν ανήκουν σε καταχώρηση, οπότε τυλίξτε τον κώδικα σε έναν έλεγχο για τη μεταβλητή `entry`:

[inline-code-attrs-start title = 'Απόσπασμα κώδικα Craft CMS Layout'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Το Craft παρέχει τη μεταβλητή `entry` όταν αποδίδει ένα αίτημα για το URL μιας καταχώρησης. Αυτό περιλαμβάνει καταχωρήσεις σε ενότητες single, όπως μια αρχική σελίδα που έχει δημιουργηθεί ως single, οπότε και αυτές οι σελίδες εμφανίζουν το widget. Για να περιορίσετε τα σχόλια σε συγκεκριμένες ενότητες, προσθέστε το widget στα πρότυπα αυτών των ενοτήτων όπως περιγράφεται στο [Προσθήκη του Widget στο Πρότυπο Καταχώρησης](#craft-cms-add-widget) αντί αυτού.

Ένα πρότυπο που ορίζει τη δική του μεταβλητή με όνομα `entry` μέσω `{% set %}` περνά επίσης αυτόν τον έλεγχο.

Χρησιμοποιήστε είτε αυτή τη μέθοδο είτε τη μέθοδο ανά ενότητα, όχι και τις δύο, ώστε το widget να μην εμφανίζεται δύο φορές στην ίδια σελίδα.