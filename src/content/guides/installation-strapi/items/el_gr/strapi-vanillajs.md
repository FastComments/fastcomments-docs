Τα frontends που δεν χρησιμοποιούν React, όπως Astro, Nuxt ή server-rendered templates, μπορούν να φορτώσουν το widget με το script του FastComments. Το template που αποδίδει την εγγραφή γράφει το `documentId` της εγγραφής σε ένα attribute `data-entry-id`, και το script το περνά στο widget ως `urlId`:

[inline-code-attrs-start title = 'Κώδικας FastComments για Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Αντικαταστήστε το `ENTRY_DOCUMENT_ID` με την έκφραση του template για το `documentId` της εγγραφής. Για παράδειγμα, σε ένα component Astro το attribute γράφεται ως `data-entry-id={article.documentId}`, και σε ένα template Vue ως `:data-entry-id="article.documentId"`.

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή της ΕΕ, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε το `region: 'eu'` στο αντικείμενο που περνάτε στο `window.FastCommentsUI`.

Το FastComments παρέχει επίσης βιβλιοθήκες components για άλλα frameworks, συμπεριλαμβανομένων των [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) και [Svelte](/guide-lib-svelte.html). Με αυτές τις βιβλιοθήκες, περάστε το `documentId` ως την επιλογή `urlId` του widget σχολίων.