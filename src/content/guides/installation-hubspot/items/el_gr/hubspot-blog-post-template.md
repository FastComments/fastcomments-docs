Ένα κωδικοποιημένο πρότυπο ανάρτησης blog (ένα αρχείο προτύπου με σχολιασμό `templateType: blog_post`) μπορεί να εμφανίσει το widget με HubL. Αυτή η μέθοδος ορίζει το `urlId` στο ID της ανάρτησης, το οποίο παραμένει το ίδιο όταν αλλάζει το URL slug της ανάρτησης.

Η δημιουργία και η επεξεργασία προτύπων στο design manager απαιτεί την άδεια Design tools στο HubSpot.

1. Στον λογαριασμό σας HubSpot, μεταβείτε στο `Content` > `Design Manager`. Αν ο λογαριασμός σας εμφανίζει μενού `More`, μεταβείτε στο `More` > `Content` > `Design Manager`.
2. Στον finder, κάντε κλικ στο πρότυπο ανάρτησης blog που χρησιμοποιεί το blog σας. Το πρότυπο εμφανίζεται στον επεξεργαστή κώδικα.
3. Βρείτε το block που εμφανίζει τη μονάδα σχολίων του HubSpot. Στο boilerplate theme του HubSpot μοιάζει ως εξής:

[inline-code-attrs-start title = 'Μονάδα Σχολίων HubSpot σε Πρότυπο Ανάρτησης Blog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Αντικαταστήστε αυτό το block με το παρακάτω snippet. Αν το πρότυπο δεν έχει block σχολίων, προσθέστε το snippet μετά το στοιχείο που εμφανίζει το `content.post_body`.

[inline-code-attrs-start title = 'Snippet Προτύπου Ανάρτησης Blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Χρησιμοποιήστε το αναπτυσσόμενο μενού `Preview` για να ελέγξετε το πρότυπο και, στη συνέχεια, κάντε κλικ στο `Publish changes`.

Αντικαταστήστε το `demo` με το tenant ID σας, το οποίο εμφανίζεται στο [code snippet στον λογαριασμό σας FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Το snippet χρησιμοποιεί τις ακόλουθες μεταβλητές HubL:

- `content.id`: το μοναδικό ID της ανάρτησης blog. Χρησιμοποιείται ως [urlId](/guide-customizations-and-configuration.html#url-id), ώστε κάθε ανάρτηση να έχει το δικό της thread.
- `content.absolute_url`: το πλήρες URL της ανάρτησης. Το FastComments το χρησιμοποιεί για να συνδέει την ανάρτηση από τα email ειδοποιήσεων και τη σελίδα moderation.
- `content.name`: ο τίτλος της ανάρτησης, ο οποίος αποθηκεύεται με το thread για χρήση στα εργαλεία moderation.

Το φίλτρο `escape_js` διαφεύγει (escapes) τις τιμές ώστε τα εισαγωγικά σε έναν τίτλο ή URL να μην χαλάσουν το JavaScript string.

Αν το πρότυπο ανάρτησης blog ανήκει σε ένα theme που δεν μπορεί να επεξεργαστεί απευθείας, όπως ένα theme εγκατεστημένο από το HubSpot marketplace, η [τεκμηρίωση child themes του HubSpot](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) περιγράφει πώς να δημιουργήσετε ένα child theme και να παρακάμψετε τα πρότυπα του γονικού theme. Ο αριθμός των child themes που μπορεί να έχει ένας λογαριασμός εξαρτάται από τη συνδρομή HubSpot του.