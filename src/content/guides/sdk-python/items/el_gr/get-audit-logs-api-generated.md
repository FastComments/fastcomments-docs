## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι | Ο tenant για τον οποίο θα διαβαστούν τα audit logs. |
| limit | integer | query | Όχι | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. |
| skip | integer | query | Όχι | Πόσα logs να παραλειφθούν, για σελιδοποίηση. |
| order | string | query | Όχι | Κατεύθυνση ταξινόμησης κατά τον χρόνο του συμβάντος. Προεπιλογή DESC (νεότερα πρώτα). |
| after | integer | query | Όχι |  |
| before | integer | query | Όχι |  |
| username | string | query | Όχι | Επιστρέφει μόνο συμβάντα που εκτέλεσε αυτό το username. |
| ip | string | query | Όχι | Επιστρέφει μόνο συμβάντα από αυτή τη διεύθυνση IP. |
| crudType | string | query | Όχι | Επιστρέφει μόνο συμβάντα αυτού του τύπου: c, r, u, d ή login. |
| resourceName | string | query | Όχι | Επιστρέφει μόνο συμβάντα για αυτόν τον πόρο, π.χ. User ή Moderator. |
| targetId | string | query | Όχι | Επιστρέφει μόνο συμβάντα των οποίων το επηρεασμένο αντικείμενο έχει αυτό το id. |
| target | string | query | Όχι | Ανεξάρτητη από πεζά/κεφαλαία αντιστοίχιση υποσυμβολοσειράς στην ετικέτα του επηρεασμένου αντικειμένου, π.χ. username ή email. |
| includeManagedTenants | boolean | query | Όχι | Επιστρέφει επίσης συμβάντα από tenants που διαχειρίζεται αυτός ο tenant. |

## Απάντηση

Επιστρέφει: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Ο ορισμός του host είναι προαιρετικός και η προεπιλογή είναι https://fastcomments.com
# Δείτε το configuration.py για μια λίστα με όλες τις υποστηριζόμενες παραμέτρους ρύθμισης.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Ο client πρέπει να ρυθμίσει τις παραμέτρους αυθεντικοποίησης και εξουσιοδότησης
# σύμφωνα με την πολιτική ασφαλείας του διακομιστή API.
# Παραδείγματα για κάθε μέθοδο auth παρέχονται παρακάτω· χρησιμοποιήστε το παράδειγμα που
# ταιριάζει στη δική σας περίπτωση χρήσης auth.

# Ρύθμιση εξουσιοδότησης με API key: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Αποσχολιάστε παρακάτω για να ορίσετε prefix (π.χ. Bearer) για το API key, αν χρειάζεται
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Εισάγετε ένα context με ένα instance του API client
with client.ApiClient(configuration) as api_client:
    # Δημιουργήστε ένα instance της κλάσης API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Ο tenant για τον οποίο θα διαβαστούν τα audit logs.
    limit = 56 # int | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. (optional)
    skip = 56 # int | Πόσα logs να παραλειφθούν, για σελιδοποίηση. (optional)
    order = client.SORTDIR() # SORTDIR | Κατεύθυνση ταξινόμησης κατά τον χρόνο του συμβάντος. Προεπιλογή DESC (νεότερα πρώτα). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Επιστρέφει μόνο συμβάντα που εκτέλεσε αυτό το username. (optional)
    ip = 'ip_example' # str | Επιστρέφει μόνο συμβάντα από αυτή τη διεύθυνση IP. (optional)
    crud_type = 'crud_type_example' # str | Επιστρέφει μόνο συμβάντα αυτού του τύπου: c, r, u, d ή login. (optional)
    resource_name = 'resource_name_example' # str | Επιστρέφει μόνο συμβάντα για αυτόν τον πόρο, π.χ. User ή Moderator. (optional)
    target_id = 'target_id_example' # str | Επιστρέφει μόνο συμβάντα των οποίων το επηρεασμένο αντικείμενο έχει αυτό το id. (optional)
    target = 'target_example' # str | Ανεξάρτητη από πεζά/κεφαλαία αντιστοίχιση υποσυμβολοσειράς στην ετικέτα του επηρεασμένου αντικειμένου, π.χ. username ή email. (optional)
    include_managed_tenants = True # bool | Επιστρέφει επίσης συμβάντα από tenants που διαχειρίζεται αυτός ο tenant. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]