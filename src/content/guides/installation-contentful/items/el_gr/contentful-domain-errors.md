Το widget ενδέχεται να εμφανίσει ένα σφάλμα εξουσιοδότησης όπως το παρακάτω:

<div class="screenshot white-bg">
    <div class="title">Λείπει η Διαμόρφωση Τομέα</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Λείπει η Διαμόρφωση Τομέα" />
</div>

Αυτό το σφάλμα σημαίνει ότι ο τομέας της σελίδας δεν βρίσκεται στη λίστα των τομέων που επιτρέπονται για τον λογαριασμό σας στο FastComments.

Προσθέστε τον τομέα του frontend που εμφανίζει τις εγγραφές Contentful σας στη [σελίδα διαμόρφωσης τομέων](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Οι δικοί τομείς του Contentful δεν χρειάζεται να προστεθούν, επειδή το widget εκτελείται στις σελίδες του frontend. Αν ο ιστότοπος εξυπηρετείται και από άλλους τομείς, όπως staging ή preview deployments, προσθέστε και αυτούς τους τομείς.