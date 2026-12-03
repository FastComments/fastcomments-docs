### Εγκατάσταση από το GitHub

Εγκαταστήστε απευθείας από ένα release tag (προτεινόμενο, πλήρως αναπαραγώγιμο):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Καθορίστε το tag αντί για ένα branch ώστε τα builds να είναι ντετερμινιστικά. Η ίδια μορφή λειτουργεί και στο `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

Κάθε [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) με tag διαθέτει επίσης και ένα έτοιμο wheel, αν προτιμάτε να εγκαταστήσετε απευθείας ένα δυαδικό artifact.

### Περιεχόμενα της Βιβλιοθήκης

Αυτή η βιβλιοθήκη περιέχει δύο modules: τον generated API client και την βασική βιβλιοθήκη Python, η οποία περιέχει utilities γραμμένα χειροκίνητα για να διευκολύνεται η εργασία με το API, συμπεριλαμβανομένης της υποστήριξης SSO.

- [Τεκμηρίωση Βιβλιοθήκης API Client](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Τεκμηρίωση Βασικής Βιβλιοθήκης, Συμπεριλαμβανομένων Παραδειγμάτων SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Δημόσια έναντι Ασφαλισμένων APIs

Για τον API client, υπάρχουν τρεις κλάσεις, οι `DefaultApi`, `PublicApi` και `ModerationApi`. Η `DefaultApi` περιέχει μεθόδους που απαιτούν το API key σας, ενώ η `PublicApi` περιέχει μεθόδους που μπορούν να κληθούν απευθείας από browser/κινητή συσκευή/κ.λπ. χωρίς αυθεντικοποίηση. Η `ModerationApi` παρέχει ένα εκτεταμένο σύνολο live και γρήγορων APIs για συντονισμό. Κάθε μέθοδος της `ModerationApi` δέχεται μια παράμετρο `sso` και μπορεί να αυθεντικοποιηθεί μέσω SSO ή μέσω session cookie του FastComments.com.