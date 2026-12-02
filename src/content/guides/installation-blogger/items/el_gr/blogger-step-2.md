Στον κώδικα του θέματος, βρείτε την ετικέτα `<data:post.body/>`. Το Blogger αντικαθιστά αυτή την ετικέτα με το περιεχόμενο κάθε ανάρτησης. Επικολλήστε τον παρακάτω κώδικα αμέσως μετά από αυτήν:

[inline-code-attrs-start title = 'Κώδικας FastComments για Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Όταν είστε συνδεδεμένοι στο FastComments, το απόσπασμα κώδικα περιέχει το tenant ID σας στη θέση του `demo`. Αν εξακολουθεί να εμφανίζει `tenantId: 'demo'`, συνδεθείτε και επαναφορτώστε αυτή τη σελίδα, ή αντικαταστήστε το `demo` με το tenant ID σας.

Κάντε κλικ στο `Save` για να αποθηκεύσετε το θέμα.

Ο κώδικας λειτουργεί ως εξής:

- Το `<b:if cond='data:blog.pageType == "item"'>` περιορίζει το widget στις σελίδες μεμονωμένων αναρτήσεων. Το Blogger αναφέρει τύπο σελίδας `item` για τις σελίδες αναρτήσεων, `index` για την αρχική σελίδα και `archive` για τις σελίδες αρχείου, οπότε το widget δεν εμφανίζεται σε σελίδες που παραθέτουν πολλές αναρτήσεις.
- Τα χαρακτηριστικά `expr:` γράφουν το ID της ανάρτησης, το μόνιμο σύνδεσμο και τον τίτλο στο στοιχείο container. Το `data:post.id` είναι το αριθμητικό ID της ανάρτησης και χρησιμοποιείται ως `urlId`, ώστε το νήμα σχολίων να παραμένει συνδεδεμένο με την ανάρτηση αν αλλάξει ο μόνιμος σύνδεσμός της. Το `data:post.url` αποθηκεύεται ως ο σύνδεσμος προς την ανάρτηση στις ειδοποιήσεις και στα εργαλεία διαχείρισης.
- Τα θέματα του Blogger είναι έγγραφα XML. Οι γραμμές `//<![CDATA[` και `//]]>` σηματοδοτούν το script ως δεδομένα χαρακτήρων, ώστε ο parser του θέματος να μην προσπαθεί να το διαβάσει ως markup.

Αν το θέμα περιέχει το `<data:post.body/>` περισσότερες από μία φορές, προσθέστε τον κώδικα μετά από μόνο ένα από αυτά. Το widget εμφανίζεται στο πρώτο στοιχείο με id `fastcomments-widget` στη σελίδα.

Ανοίξτε οποιαδήποτε δημοσιευμένη ανάρτηση για να επιβεβαιώσετε ότι το widget σχολίων εμφανίζεται κάτω από το περιεχόμενο της ανάρτησης.