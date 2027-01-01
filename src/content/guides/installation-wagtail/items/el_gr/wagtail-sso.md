Με το Secure SSO, οι επισκέπτες που είναι συνδεδεμένοι στον ιστότοπό σας Django σχολιάζουν με τον λογαριασμό του ιστότοπού τους. Το [FastComments Django package](/guide-lib-django.html) δημιουργεί τα υπογεγραμμένα δεδομένα SSO στον διακομιστή και εξάγει το widget με ένα template tag.

Το πακέτο υποστηρίζει Django 4.2, 5.0, 5.1 και 5.2, και απαιτεί Python 3.10 ή νεότερη. Το Wagtail 8.1 υποστηρίζει Django 5.2, 6.0 και 6.1, οπότε με Wagtail 8.1 το πακέτο ισχύει για έργα που χρησιμοποιούν Django 5.2. Σε άλλες εκδόσεις του Django, δημιουργήστε τα δεδομένα SSO στον δικό σας κώδικα διακομιστή όπως περιγράφεται στην [τεκμηρίωση Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

#### Χρήση του Πακέτου στο Πρότυπο των Σχολίων

Εγκαταστήστε το πακέτο και προσθέστε το `fastcomments_django` στο `INSTALLED_APPS` όπως περιγράφεται στην [τεκμηρίωση του πακέτου](/guide-lib-django.html). Στη συνέχεια, προσθέστε τη ρύθμιση στο αρχείο settings σας:

[inline-code-attrs-start title = 'Ρυθμίσεις FastComments'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

Το `API_KEY` είναι το [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) σας. Μην το εξάγετε σε template ή σε JavaScript.

Αντικαταστήστε το περιεχόμενο του `includes/fastcomments.html` με το template tag:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

Οι σύνδεσμοι σύνδεσης και αποσύνδεσης του widget χρησιμοποιούν τα Django URL patterns με όνομα `login` και `logout`. Αν το έργο σας χρησιμοποιεί άλλα URLs, ορίστε τα `LOGIN_URL` και `LOGOUT_URL` στις ρυθμίσεις `SSO`.

Το tag διαβάζει τον συνδεδεμένο χρήστη από το request. Οι λογαριασμοί διαχειριστή Wagtail είναι χρήστες Django, οπότε ένας συντάκτης που είναι συνδεδεμένος στο admin σχολιάζει επίσης με αυτόν τον λογαριασμό στον δημόσιο ιστότοπο.

Από προεπιλογή, το πακέτο χρησιμοποιεί το πρωτεύον κλειδί του χρήστη Django ως FastComments user ID. Η τεκμηρίωση του πακέτου περιγράφει πώς να αντιστοιχίσετε το ID, το όνομα και το avatar σε άλλα πεδία. Επιλέξτε το ID πριν την κυκλοφορία, επειδή η μεταβολή του αργότερα αποσυνδέει τους χρήστες από τα υπάρχοντα σχόλιά τους.

Η έξοδος αυτού του template περιέχει δεδομένα για τον συνδεδεμένο χρήστη. Μην το τοποθετείτε μέσα σε cached template fragment και μην το σερβίρετε από page cache που μοιράζεται μεταξύ χρηστών.