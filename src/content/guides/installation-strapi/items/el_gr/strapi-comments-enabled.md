Ένα πεδίο Boolean στον τύπο περιεχομένου επιτρέπει στους συντάκτες να απενεργοποιούν τα σχόλια για μεμονωμένες εγγραφές. Το frontend διαβάζει το πεδίο και εμφανίζει το widget μόνο όταν τα σχόλια είναι ενεργοποιημένα.

#### Προσθήκη του πεδίου στο Content-Type Builder

Το Content-Type Builder είναι διαθέσιμο μόνο όταν το Strapi εκτελείται σε λειτουργία development.

1. Ανοίξτε το Content-Type Builder και επιλέξτε τον τύπο συλλογής, για παράδειγμα Article.
2. Κάντε κλικ στο Add another field και επιλέξτε Boolean.
3. Εισάγετε `commentsEnabled` ως όνομα. Στις ρυθμίσεις για προχωρημένους, ορίστε την προεπιλεγμένη τιμή σε `true`.
4. Κάντε κλικ στο Finish και μετά στο Save.

Το Content-Type Builder γράφει το πεδίο στο αρχείο `schema.json` του τύπου περιεχομένου, για παράδειγμα `src/api/article/content-types/article/schema.json`. Το attribute μπορεί επίσης να προστεθεί απευθείας σε αυτό το αρχείο:

[inline-code-attrs-start title = 'Attribute στο schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Έλεγχος του πεδίου στο Frontend

Το REST API επιστρέφει το πεδίο μαζί με τα υπόλοιπα πεδία της εγγραφής. Στη σελίδα Next.js από το Βήμα 2, εμφανίστε το component `FastComments` μόνο όταν το πεδίο δεν είναι `false`:

[inline-code-attrs-start title = 'Υπό συνθήκη εμφάνιση'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Αν είστε συνδεδεμένοι στο FastComments, το παραπάνω απόσπασμα περιέχει το tenant ID σας. Διαφορετικά, αντικαταστήστε το `demo` με το tenant ID σας.

Ο έλεγχος χρησιμοποιεί `!== false` ώστε οι εγγραφές χωρίς τιμή για το πεδίο, όπως εγγραφές που δημιουργήθηκαν πριν την προσθήκη του πεδίου, να εξακολουθούν να εμφανίζουν σχόλια.

Η απόκρυψη του widget δεν διαγράφει τα υπάρχοντα σχόλια της εγγραφής. Εμφανίζονται ξανά όταν το πεδίο οριστεί ξανά σε `true`.