Το FastComments υποστηρίζει επίσης την LTI 1.3 Dynamic Registration στο Canvas. Αντί να δημιουργήσετε ένα Developer Key και να αντιγράψετε χειροκίνητα ένα Client ID, το Canvas εγγράφει το FastComments για εσάς, και ένας κωδικός εγγραφής τον συνδέει με τον λογαριασμό σας στο FastComments.

#### Αποκτήστε έναν Κωδικό Εγγραφής

1. Μεταβείτε στη <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">σελίδα ρυθμίσεων LTI 1.3 του FastComments σας</a>.
2. Αφήστε το **Platform** στο **Auto-detect** και κάντε κλικ στο **Generate URL**.
3. Κρατήστε το URL που εμφανίζεται. Ο κωδικός είναι το τελευταίο τμήμα του. Λήγει 30 λεπτά μετά τη δημιουργία του και λειτουργεί μία φορά.

#### Εγγραφή του FastComments στο Canvas

1. Συνδεθείτε στο Canvas ως διαχειριστής και μεταβείτε στο **Admin** > ο λογαριασμός σας > **Apps** > **Manage**.
2. Κάντε κλικ στο **Install a New App**, επιλέξτε **Dynamic Registration**, και εισαγάγετε αυτό το **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Το Canvas ανοίγει μια οθόνη του FastComments που ζητά έναν κωδικό εγγραφής. Επικολλήστε το URL από το προηγούμενο βήμα (ή μόνο τον κωδικό στο τέλος του) και κάντε κλικ στο **Connect**.
4. Ελέγξτε την εφαρμογή στο Canvas και ολοκληρώστε την εγκατάσταση. Το FastComments ζητά τις θέσεις **Assignment View**, **Rich Content Editor** και **Link Selection** (στοιχείο ενότητας) και το επίπεδο απορρήτου **Public**, ώστε τα ονόματα, τα email και τα avatar να χρησιμοποιούνται για τη σύνδεση μαθητών και εκπαιδευτικών.

Η νέα ρύθμιση εμφανίζεται στη <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">σελίδα Canvas LTI του FastComments σας</a>, και οι εκκινήσεις λειτουργούν με τον ίδιο τρόπο όπως μια ρύθμιση που έγινε με Developer Key. Συνεχίστε με το [Add to a Course](#canvas-lms-add-to-course).

Αν η οθόνη κωδικού λέει ότι ο κωδικός δεν βρέθηκε, έχει λήξει ή έχει ήδη χρησιμοποιηθεί. Δημιουργήστε ένα νέο URL και δοκιμάστε ξανά.