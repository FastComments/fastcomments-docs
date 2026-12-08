Το πακέτο εγκαθιστά τέσσερις τύπους ενοτήτων. Το Joomla δεν τις τοποθετεί σε καμία σελίδα μέχρι να το κάνετε εσείς.

| Ενότητα | Περιγραφή |
|---|---|
| **FastComments - Widget** | Σχόλια, live chat, collab chat ή image chat σε οποιαδήποτε σελίδα. |
| **FastComments - Recent Comments** | Τα πιο πρόσφατα σχόλια σε όλο τον ιστότοπό σας. |
| **FastComments - Recent Discussions** | Οι σελίδες με την πιο πρόσφατη δραστηριότητα συζητήσεων. |
| **FastComments - Top Pages** | Οι σελίδες σας με τα περισσότερα σχόλια. |

## Προσθήκη ενότητας

1. Μεταβείτε στο `Content > Site Modules` και κάντε κλικ στο `New`.
2. Επιλέξτε μία από τις ενότητες `FastComments - ...`.
3. Επιλέξτε μια θέση προτύπου, όπως μια πλευρική στήλη.
4. Χρησιμοποιήστε τα **Menu Assignment** και **Access** για να επιλέξετε στις σελίδες που εμφανίζεται και ποιοι τη βλέπουν.
5. Αποθηκεύστε.

Οι ενότητες χρησιμοποιούν το Tenant ID, την περιοχή και τις ρυθμίσεις SSO του plugin. Οι Recent Comments, Recent Discussions και Top Pages μπορούν να ορίσουν το δικό τους Tenant ID, και οι Recent Comments και Recent Discussions ορίζουν τον αριθμό των στοιχείων που εμφανίζονται (1 έως 50). Η καρτέλα Advanced περιλαμβάνει τις επιλογές Layout, Module Class και Caching των βασικών ενοτήτων.

<div class="screenshot white-bg">
    <div class="title">Recent Comments σε πλευρική στήλη</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments σε πλευρική στήλη" />
</div>

## Ενότητα Widget

<div class="screenshot white-bg">
    <div class="title">Ενότητα Widget ρυθμισμένη ως Live Chat σε όλο τον ιστότοπο</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Ενότητα Widget ρυθμισμένη ως Live Chat σε όλο τον ιστότοπο" />
</div>

| Ρύθμιση | Περιγραφή |
|---|---|
| **Widget** | Σχόλια, Live Chat, Collab Chat, Collab Chat + Comments ή Image Chat. |
| **Thread Identifier** | Κενό δίνει σε κάθε σελίδα το δικό της νήμα: μια σελίδα άρθρου χρησιμοποιεί το νήμα του άρθρου, οι άλλες σελίδες χρησιμοποιούν το URL τους. Μια τιμή κάνει κάθε σελίδα στην οποία εμφανίζεται η ενότητα να μοιράζεται αυτό το νήμα, όπως `site-chat` για live chat σε όλο τον ιστότοπο. |
| **Content Selector** | Για Collab Chat και Image Chat, ένας CSS selector για το στοιχείο στο οποίο θα συνδεθεί. |

Η ενότητα Widget τοποθετεί το FastComments σε σελίδες που δεν καλύπτει το plugin, όπως σελίδες επικοινωνίας, σελίδες κατηγοριών και components τρίτων. Σε μια σελίδα άρθρου μπορεί να προσθέσει ένα διαφορετικό widget στο νήμα του άρθρου, όπως ένα live chat δίπλα στα σχόλια του plugin. Δεν επαναλαμβάνει ένα widget που η σελίδα εμφανίζει ήδη για το ίδιο νήμα, οπότε μια ενότητα Comments σε άρθρο όπου το plugin εμφανίζει σχόλια δεν αποδίδει τίποτα.