Δημιουργήστε τον ιστότοπο και ξεκινήστε τον τοπικό διακομιστή από τον ριζικό φάκελο του project:

[inline-code-attrs-start title = 'Προεπισκόπηση του Ιστότοπου'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Ανοίξτε ένα άρθρο στο `http://localhost:8000/`. Το widget εμφανίζεται κάτω από το άρθρο.

Η επιλογή `--autoreload` παρακολουθεί το περιεχόμενο, το αρχείο ρυθμίσεων και το theme. Δεν παρακολουθεί τους φακέλους στο `THEME_TEMPLATES_OVERRIDES`, οπότε επανεκκινήστε την εντολή μετά την επεξεργασία του `theme_overrides/article.html`.

#### SITEURL σε Ανάπτυξη και Παραγωγή

Ένα project που δημιουργείται με το `pelican-quickstart` έχει δύο αρχεία ρυθμίσεων:

- Το `pelicanconf.py` χρησιμοποιείται για τοπική ανάπτυξη και ορίζει `SITEURL = ""`. Το template τότε παραλείπει το `url`, και το widget χρησιμοποιεί τη διεύθυνση της σελίδας στον browser.
- Το `publishconf.py` χρησιμοποιείται για τον δημοσιευμένο ιστότοπο. Ορίστε το `SITEURL` σε αυτό το αρχείο στη διεύθυνση του ιστότοπου, συμπεριλαμβανομένου του `https://` και χωρίς trailing slash.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

Το `publishconf.py` εισάγει τις ρυθμίσεις από το `pelicanconf.py`, οπότε το `THEME_TEMPLATES_OVERRIDES` δεν χρειάζεται να επαναληφθεί.

Δημιουργήστε την έκδοση παραγωγής του ιστότοπου με το `publishconf.py`, και στη συνέχεια κάντε deploy τον φάκελο `output` με τη συνήθη ροή εργασίας σας:

[inline-code-attrs-start title = 'Δημιουργία του Ιστότοπου Παραγωγής'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

Το `urlId` ενός άρθρου είναι το ίδιο και στις δύο εκδόσεις, οπότε τα σχόλια που δημοσιεύονται στην τοπική προεπισκόπηση προστίθενται στο thread του δημοσιευμένου άρθρου.