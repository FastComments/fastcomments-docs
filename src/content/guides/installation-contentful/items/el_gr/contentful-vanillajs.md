Τα frontends που αποδίδουν HTML από ένα template, ή που δεν χρησιμοποιούν μια βιβλιοθήκη framework του FastComments, μπορούν να φορτώσουν το widget με το script FastComments VanillaJS. Το template γράφει το `sys.id` της καταχώρισης σε ένα attribute `data-entry-id` στο container του widget, και το script το περνά στο widget ως `urlId`.

Προσθέστε τα παρακάτω στο template που αποδίδει μια καταχώριση, στη θέση όπου πρέπει να εμφανίζονται τα σχόλια. Αντικαταστήστε το `ENTRY_ID` με την έκφραση του template που εξάγει το `sys.id` της καταχώρισης.

[inline-code-attrs-start title = 'Contentful FastComments Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Για λογαριασμούς στην περιοχή της ΕΕ, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε `region: 'eu'` στο αντικείμενο ρυθμίσεων.

Σε μια single-page application που ανακτά καταχωρίσεις στον browser με τη βιβλιοθήκη `contentful`, περάστε το `entry.sys.id` απευθείας στο `urlId` αντί να το διαβάζετε από ένα attribute.

Το FastComments διαθέτει επίσης βιβλιοθήκες για άλλα frontend frameworks. Καθένα από αυτά δέχεται μια επιλογή `urlId` που λαμβάνει το ID της καταχώρισης με τον ίδιο τρόπο:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)