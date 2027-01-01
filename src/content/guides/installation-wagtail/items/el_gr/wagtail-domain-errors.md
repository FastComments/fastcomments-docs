Το widget μπορεί να εμφανίσει ένα σφάλμα εξουσιοδότησης όπως το παρακάτω:

<div class="screenshot white-bg">
    <div class="title">Λείπει η Διαμόρφωση Τομέα</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Λείπει η Διαμόρφωση Τομέα" />
</div>

Αυτό το σφάλμα σημαίνει ότι ο τομέας της σελίδας δεν βρίσκεται στη λίστα των τομέων που επιτρέπονται για τον λογαριασμό σας στο FastComments.

Προσθέστε τον τομέα από τον οποίο σερβίρεται ο ιστότοπος Wagtail σας στη [σελίδα διαμόρφωσης τομέων](https://fastcomments.com/auth/my-account/configure-domains) του λογαριασμού σας. Εάν το project έχει πολλαπλούς ιστότοπους κάτω από `Settings` → `Sites`, ή έναν ξεχωριστό τομέα staging, προσθέστε κάθε τομέα που θα πρέπει να φορτώνει σχόλια.

Το widget λειτουργεί στο `localhost` χωρίς να χρειάζεται να προστεθεί ως τομέας.