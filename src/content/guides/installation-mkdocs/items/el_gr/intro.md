Αυτός ο οδηγός προσθέτει το ζωντανό widget σχολίων FastComments σε έναν ιστότοπο τεκμηρίωσης που είναι χτισμένος με MkDocs.

Το MkDocs δεν περιλαμβάνει σύστημα σχολίων. Το widget προστίθεται μέσω της ρύθμισης `theme.custom_dir`, η οποία παρακάμπτει μεμονωμένα πρότυπα του θέματος από έναν φάκελο στο έργο σας. Το εγκατεστημένο θέμα δεν τροποποιείται.

Οι οδηγίες εξαρτώνται από το θέμα που έχει οριστεί στο `mkdocs.yml`:

- Για το Material for MkDocs (`name: material`), ξεκινήστε από το [Βήμα 1: Ρύθμιση του φακέλου Overrides](#mkdocs-material-step-1).
- Για τα θέματα που περιλαμβάνονται στο MkDocs (`name: mkdocs` και `name: readthedocs`), δείτε το [Προσθήκη σχολίων στα θέματα mkdocs και readthedocs](#mkdocs-built-in-themes).

Οι συντηρητές του Material for MkDocs έχουν ανακοινώσει ότι το θέμα θα φτάσει στο τέλος του κύκλου ζωής του στις 5 Μαΐου 2027 ([Επερχόμενες αλλαγές](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Τα βήματα σε αυτόν τον οδηγό ισχύουν για την έκδοση 9.

Αυτός ο οδηγός απαιτεί λογαριασμό FastComments. [Μπορείτε να δημιουργήσετε λογαριασμό εδώ.](https://fastcomments.com/auth/tenant-signup?packageId=flex)