Στην ουρά μια εργασία δέσμης που αντιστρέφει κάθε μετανάστευση από μία εργασία migrate-pages, ξεκινώντας από τη νεότερη. Διαθέσιμη για 90 ημέρες.
Οι εγγραφές που άλλαξαν μετά τη μετανάστευση δεν επηρεάζονται, ώστε μια μεταγενέστερη επεξεργασία να μην αντικαθίσταται ποτέ.
Κάντε polling στο GET /api/v1/batch-jobs/{batchJobId} για τα πλήθη των επαναφερόμενων/παραλειπόμενων.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| undoId | string | path | Ναι |  |

## Απάντηση

Επιστρέφει: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα undo_page_migrations'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Ο ορισμός του host είναι προαιρετικός και εξ ορισμού είναι https://fastcomments.com
# Δείτε το configuration.py για μια λίστα με όλες τις υποστηριζόμενες παραμέτρους διαμόρφωσης.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Ο πελάτης πρέπει να ρυθμίσει τις παραμέτρους αυθεντικοποίησης και εξουσιοδότησης
# σύμφωνα με την πολιτική ασφαλείας του διακομιστή API.
# Παραδείγματα για κάθε μέθοδο auth παρέχονται παρακάτω, χρησιμοποιήστε το παράδειγμα που
# ταιριάζει στην περίπτωση χρήσης auth σας.

# Ρύθμιση εξουσιοδότησης με API key: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Αποσχολιάστε παρακάτω για να ρυθμίσετε πρόθεμα (π.χ. Bearer) για το API key, αν χρειάζεται
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Εισάγετε ένα context με ένα instance του API client
with client.ApiClient(configuration) as api_client:
    # Δημιουργήστε ένα instance της κλάσης API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    undo_id = 'undo_id_example' # str | 

    try:
        api_response = api_instance.undo_page_migrations(tenant_id, undo_id)
        print("The response of DefaultApi->undo_page_migrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->undo_page_migrations: %s\n" % e)
[inline-code-end]