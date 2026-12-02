Ένα εργαλείο LTI 1.3 που δεν βρίσκεται ήδη στη βιβλιοθήκη App του itslearning πρέπει να εγγραφεί από το itslearning. Η τεκμηρίωση για προγραμματιστές του itslearning περιγράφει δύο διαδρομές:

- Εγγραφή στη βιβλιοθήκη App. Το itslearning προσθέτει ένα εργαλείο στην παγκόσμια βιβλιοθήκη App του όταν το ζητήσει ένας κοινός πελάτης. Το αίτημα περνά από το τοπικό σας γραφείο του itslearning.
- Εγγραφή μόνο για τον ιστότοπο. Η δυνατότητα εγγραφής της δικής σας εφαρμογής μόνο για τον δικό σας ιστότοπο μπορεί να ενεργοποιηθεί από την τοπική υποστήριξη του itslearning.

Επικοινωνήστε με την επαφή υποστήριξης του itslearning, ζητήστε μία από αυτές τις διαδρομές για το FastComments και παρέχετε τις παρακάτω τιμές.

#### Ρύθμιση παραμέτρων του εργαλείου FastComments

Το itslearning ζητά από τον πάροχο του εργαλείου τις εξής τιμές:

| Πεδίο itslearning | Τιμή FastComments |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### Επίπεδο απορρήτου

Το επίπεδο απορρήτου του itslearning για ένα εργαλείο είναι από προεπιλογή Anonymous. Ζητήστε ένα επίπεδο απορρήτου που στέλνει το όνομα και το email του χρήστη. Το FastComments χρησιμοποιεί το όνομα ως εμφανιζόμενο όνομα του σχολιαστή και το email για ειδοποιήσεις. Όταν δεν αποστέλλεται όνομα, οι σχολιαστές εμφανίζονται ως "LMS User".

#### Deployment ID

Το itslearning μπορεί να δημιουργήσει ένα Deployment ID για κάθε ιστότοπο πελάτη ή να χρησιμοποιήσει ένα παγκόσμιο Deployment ID για το εργαλείο. Ζητήστε ένα Deployment ID για τον ιστότοπό σας.

#### Τιμές που επιστρέφει το itslearning

Μετά την εγγραφή, το itslearning παρέχει:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

Κρατήστε αυτές τις τιμές για το επόμενο βήμα.