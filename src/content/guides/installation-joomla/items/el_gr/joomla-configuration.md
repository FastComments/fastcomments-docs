Οι ρυθμίσεις του plugin βρίσκονται στο `System > Manage > Plugins > Content - FastComments`. Τα modules χρησιμοποιούν το Tenant ID, την περιοχή και τις ρυθμίσεις SSO του plugin, οπότε αυτός είναι ο μόνος χώρος που χρειάζεται να καταχωρηθούν.

<div class="screenshot white-bg">
    <div class="title">Ρυθμίσεις Plugin</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Ρυθμίσεις Plugin" />
</div>

## Καρτέλα Plugin

| Ρύθμιση | Περιγραφή |
|---|---|
| **Tenant ID** | Το Tenant ID του FastComments σας, από [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Απαιτείται. |
| **API Secret** | Από την ίδια σελίδα. Απαραίτητο για το Secure SSO, τον συγχρονισμό σελίδων και τα emails συγγραφέων. |
| **Data Region** | **United States** για λογαριασμούς στο fastcomments.com, **European Union** για λογαριασμούς στο eu.fastcomments.com. Η επιλογή **Custom** εμφανίζει τα πεδία CDN URL και Site URL για αποκλειστική ανάπτυξη. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, ή Image Chat. Δείτε τα Commenting Styles. |
| **Comment Counts in Listings** | Εμφανίζει τον αριθμό σχολίων κάθε άρθρου στις προβολές κατηγορίας, blog, featured και αρχείου. |

## Καρτέλα Where to Show

| Ρύθμιση | Περιγραφή |
|---|---|
| **Who Sees Comments** | Το επίπεδο πρόσβασης προβολής που χρειάζεται ένας επισκέπτης για να δει σχόλια και μετρητές. Προεπιλογή: Public. |
| **Categories** | Όλες οι κατηγορίες, μόνο οι επιλεγμένες κατηγορίες, ή όλες εκτός από τις επιλεγμένες. Οι υποκατηγορίες δεν συμπεριλαμβάνονται αυτόματα. |

Χρησιμοποιήστε το **Who Sees Comments** για να περιορίσετε τα σχόλια σε μια ομάδα χρηστών. Η δική του ρύθμιση **Access** του plugin, στη δεξιά στήλη, πρέπει να παραμείνει Public, επειδή τα webhooks του FastComments φτάνουν στον ιστότοπο ως επισκέπτης.

Κάθε άρθρο μπορεί να παρακάμψει αυτούς τους κανόνες από την καρτέλα FastComments του στο επεξεργαστή άρθρων. Δείτε τις Per-Article Settings.

## Αναγνωριστικά νημάτων

Το νήμα σχολίων κάθε άρθρου αναγνωρίζεται από το `joomla-article-<id>`, χρησιμοποιώντας τον αριθμητικό ID του άρθρου, ώστε το νήμα να παραμένει το ίδιο όταν αλλάζει ο τίτλος, το alias ή η κατηγορία του άρθρου. Το URL της σελίδας που αποστέλλεται με το νήμα είναι το canonical URL του άρθρου, χωρίς παραμέτρους παρακολούθησης όπως το `utm_source`.

<sup>Σημείωση!</sup> Το widget σχολίων εμφανίζεται μόνο στην προβολή μεμονωμένου άρθρου. Οι προβολές κατηγορίας, blog, featured και αρχείου εμφανίζουν έναν μετρητή σχολίων όταν είναι ενεργοποιημένο το **Comment Counts in Listings**.