Ένα αντικείμενο `FeedPost` αναπαριστά μια ανάρτηση σε ένα feed του FastComments. Ένα feed είναι μια ροή αναρτήσεων με τα δικά τους νήματα σχολίων, τα οποία αποδίδονται από το widget Feed. Κάθε ανάρτηση έχει έναν συγγραφέα, προαιρετικό εμπλουτισμένο περιεχόμενο, μέσα και συνδέσμους, και μπορεί να επισημανθεί με ετικέτες ώστε ένα feed να μπορεί να φιλτραριστεί.

Η δομή του αντικειμένου `FeedPost` είναι η εξής:

[inline-code-attrs-start title = 'Δομή FeedPost'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface FeedPost {
    /** READONLY. Η λίστα αναρτήσεων το επιστρέφει ως id. **/
    _id: string
    /** READONLY **/
    tenantId: string
    title?: string
    /** Το id του χρήστη FastComments ή SSO που έγραψε την ανάρτηση. **/
    fromUserId?: string
    /** Συμπληρώνεται από τον χρήστη όταν δεν οριστεί. **/
    fromUserDisplayName?: string | null
    /** READONLY. Συμπληρώνεται από τον χρήστη. **/
    fromUserAvatar?: string | null
    /** Χρησιμοποιείται για το φιλτράρισμα ενός feed. **/
    tags?: string[]
    /** Αποθηκεύεται για δική σας χρήση. Τα feeds ταξινομούνται πάντα με τις νεότερες πρώτες. **/
    weight?: number
    /** Ελεύθερα ζεύγη κλειδί/τιμή για δική σας χρήση. **/
    meta?: Record<string, string>
    /** Καθαρισμένο HTML. **/
    contentHTML?: string
    media?: FeedPostMediaItem[]
    links?: FeedPostLink[]
    /** READONLY **/
    createdAt: string
    /** READONLY. Τύπος αντίδρασης σε πλήθος. **/
    reacts?: Record<string, number>
    /** READONLY **/
    commentCount?: number | null
}

interface FeedPostMediaItem {
    title?: string
    /** Πού οδηγεί το στοιχείο μέσου όταν γίνει κλικ. **/
    linkUrl?: string
    /** Μία καταχώρηση ανά απόδοση. Το widget επιλέγει την καλύτερη εφαρμογή. **/
    sizes: FeedPostMediaItemAsset[]
}

interface FeedPostMediaItemAsset {
    w: number
    h: number
    src: string
}

interface FeedPostLink {
    /** Το κείμενο του συνδέσμου, όπως "Εγγραφείτε τώρα". **/
    text?: string
    /** Μια επικεφαλίδα που εμφανίζεται με τον σύνδεσμο. **/
    title?: string
    /** Μια περιγραφή που εμφανίζεται με τον σύνδεσμο. **/
    description?: string
    url?: string
}
[inline-code-end]

Σημειώσεις:

- Ορισμένα από αυτά τα πεδία είναι σημειωμένα ως `READONLY` - αυτά επιστρέφονται από το API αλλά δεν μπορούν να οριστούν.
- Τα σχόλια σε μια ανάρτηση είναι κανονικά σχόλια των οποίων το `urlId` είναι `post:` ακολουθούμενο από το id της ανάρτησης. Χρησιμοποιήστε αυτή την τιμή με το Comment API για να διαβάσετε ή να δημιουργήσετε σχόλια σε μια ανάρτηση.