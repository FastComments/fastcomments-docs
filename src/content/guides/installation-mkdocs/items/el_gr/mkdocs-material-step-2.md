Το Material for MkDocs περιλαμβάνει το template `partials/comments.html` στο τέλος του περιεχομένου της σελίδας. Η δική του έκδοση αυτού του αρχείου στο theme είναι κενή.

Αντιγράψτε τον παρακάτω κώδικα στο `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Το template εξάγει μια επικεφαλίδα, η οποία μεταφράζεται από το theme στη γλώσσα του ιστότοπου, και ένα κενό container. Το attribute `data-page` του container περιέχει τις τιμές για την τρέχουσα σελίδα:

- Το `urlId` ταυτοποιεί το νήμα σχολίων της σελίδας. Είναι η διαδρομή της σελίδας εντός του ιστότοπου, για παράδειγμα `/guide/install/`, ή `/` για την αρχική σελίδα. Μια σελίδα μπορεί να ορίσει διαφορετική τιμή με το `comments_id`, όπως περιγράφεται στο [Μετακίνηση ή Μετονομασία Σελίδων](#mkdocs-moving-pages).
- Το `url` είναι το πλήρες URL της σελίδας, που δημιουργείται από το `site_url`.
- Το `pageTitle` είναι ο τίτλος που εμφανίζεται για τη σελίδα στα εργαλεία διαμεσολάβησης (moderation).

Το φίλτρο `tojson` διαφεύγει (escapes) τις τιμές, ώστε τα εισαγωγικά σε έναν τίτλο να μην χαλάσουν τη σήμανση. Διατηρήστε τα μονά εισαγωγικά γύρω από την τιμή του `data-page`, επειδή το JSON περιέχει διπλά εισαγωγικά.

Το `page.url` δεν περιλαμβάνει τη διαδρομή που έχει οριστεί στο `site_url`. Αν δημοσιεύετε πολλά αντίγραφα της τεκμηρίωσης με τον ίδιο λογαριασμό FastComments, όπως έναν φάκελο ανά έκδοση, οι σελίδες με την ίδια διαδρομή μοιράζονται το ίδιο νήμα. Για να τις διαχωρίσετε, προσθέστε ένα πρόθεμα στην τιμή, για παράδειγμα `"/v2/" ~ page.url`.