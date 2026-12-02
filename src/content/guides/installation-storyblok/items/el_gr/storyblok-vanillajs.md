Τα frontends που αποδίδουν HTML από ένα template, ή που δεν χρησιμοποιούν μια βιβλιοθήκη framework της FastComments, μπορούν να φορτώσουν το widget με το script FastComments VanillaJS. Το template γράφει το `uuid` της ιστορίας σε ένα attribute `data-story-uuid` στο container του widget, και το script το περνά στο widget ως `urlId`.

Προσθέστε τα παρακάτω στο template που αποδίδει μια ιστορία, στη θέση όπου πρέπει να εμφανίζονται τα σχόλια. Αντικαταστήστε το `STORY_UUID` με την έκφραση του template που εξάγει το `uuid` της ιστορίας.

[inline-code-attrs-start title = 'Κώδικας FastComments για Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Αν είστε συνδεδεμένοι στη FastComments, το παραπάνω snippet περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Για λογαριασμούς στην περιοχή της ΕΕ, φορτώστε το script από το `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` και προσθέστε `region: 'eu'` στο αντικείμενο ρυθμίσεων.

Σε μια single-page application που ανακτά ιστορίες στον browser, περάστε το `story.uuid` απευθείας στο `urlId` αντί να το διαβάζετε από ένα attribute. Το `@storyblok/api-client` υποστηρίζει τις τρέχουσες εκδόσεις των Chrome, Edge, Firefox και Safari.

Η FastComments διαθέτει επίσης βιβλιοθήκες για άλλα frontend frameworks. Καθένα από αυτά δέχεται μια επιλογή `urlId` που λαμβάνει το UUID της ιστορίας με τον ίδιο τρόπο:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)