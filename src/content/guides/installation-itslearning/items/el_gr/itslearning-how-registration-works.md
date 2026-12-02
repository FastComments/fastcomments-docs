Το itslearning είναι πιστοποιημένο από την 1EdTech ως πλατφόρμα LTI Advantage Complete. Η πιστοποίηση καλύπτει τα LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, και Assignment and Grade Services 2.0. Δείτε τη [λίστα πιστοποίησης 1EdTech για το itslearning](https://site.imsglobal.org/certifications?query=itslearning).

Το itslearning δεν τεκμηριώνει το LTI Dynamic Registration, επομένως το URL εγγραφής που δημιουργείται στη σελίδα <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 Configuration</a> του FastComments δεν χρησιμοποιείται για το itslearning. Η σύνδεση ρυθμίζεται χειροκίνητα με την ανταλλαγή τιμών διαμόρφωσης:

1. Ζητάτε την εγγραφή από την υποστήριξη του itslearning και τους δίνετε τα endpoints του FastComments.
2. Το itslearning επιστρέφει ένα Client ID, ένα Deployment ID, και τα endpoints της πλατφόρμας του.
3. Η υποστήριξη του FastComments καταχωρεί αυτές τις τιμές στον λογαριασμό σας στο FastComments.
4. Ένας διαχειριστής συστήματος προσθέτει την εφαρμογή FastComments στο **Administration** > **Manage apps**.
5. Οι εκπαιδευτικοί προσθέτουν το FastComments στα σχέδια μαθημάτων.

Κάθε στοιχείο FastComments σε ένα μάθημα αποκτά το δικό του νήμα σχολίων, με κλειδί το LTI resource link ID.