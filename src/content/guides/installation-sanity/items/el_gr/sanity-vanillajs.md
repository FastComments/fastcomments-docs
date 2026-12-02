Frontends που δεν χρησιμοποιούν React, όπως Astro, Nuxt ή server-rendered templates, μπορούν να φορτώσουν το widget με το script του FastComments. Το template που αποδίδει το post γράφει το `_id` του εγγράφου σε ένα attribute `data-document-id`, και το script το περνά στο widget ως `urlId`:

[inline-code-attrs-start title = 'Κώδικας FastComments για Sanity'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Αντικαταστήστε το `SANITY_DOCUMENT_ID` με την έκφραση του template για το δημοσιευμένο `_id` του εγγράφου. Για παράδειγμα, σε ένα component Astro το attribute γράφεται ως `data-document-id={post._id}`, και σε ένα template Vue ως `:data-document-id="post._id"`.

Αν ο λογαριασμός σας στο FastComments βρίσκεται στην περιοχή EU, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε το `region: 'eu'` στο αντικείμενο που περνάτε στο `window.FastCommentsUI`.

Το FastComments παρέχει επίσης βιβλιοθήκες components για άλλα frameworks, συμπεριλαμβανομένων των [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) και [Svelte](/guide-lib-svelte.html). Με αυτές τις βιβλιοθήκες, περάστε το `_id` ως την επιλογή `urlId` του widget σχολίων.