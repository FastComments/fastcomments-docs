Το Wagtail περιλαμβάνει μια λειτουργία σχολίων στον επεξεργαστή σελίδων. Οι συντάκτες τη χρησιμοποιούν για να αφήνουν σημειώσεις στα πεδία μιας σελίδας και να απαντούν ο ένας στον άλλον στο περιβάλλον διαχείρισης. Αυτά τα σχόλια δεν εμφανίζονται στους επισκέπτες του ιστότοπου και δεν σχετίζονται με το FastComments. Και τα δύο μπορούν να χρησιμοποιούνται στον ίδιο ιστότοπο.

Τα σχόλια διαχείρισης είναι ενεργοποιημένα από προεπιλογή. Ελέγχονται μέσω μιας ρύθμισης του Django:

[inline-code-attrs-start title = 'Απενεργοποίηση σχολίων διαχείρισης Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Αυτή η ρύθμιση δεν έχει καμία επίδραση στο widget του FastComments. Τα σχόλια του FastComments συντονίζονται στον [λογαριασμό FastComments](https://fastcomments.com/auth/my-account) σας, όχι στο περιβάλλον διαχείρισης του Wagtail.