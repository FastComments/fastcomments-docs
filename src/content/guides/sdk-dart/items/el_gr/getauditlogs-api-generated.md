## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι | Ο tenant για τον οποίο θα διαβαστούν τα audit logs. |
| limit | integer | query | Όχι | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. |
| skip | integer | query | Όχι | Πόσα logs να παραλειφθούν, για σελιδοποίηση. |
| order | string | query | Όχι | Κατεύθυνση ταξινόμησης κατά τον χρόνο του γεγονότος. Προεπιλογή DESC (νεότερα πρώτα). |
| after | integer | query | Όχι |  |
| before | integer | query | Όχι |  |
| username | string | query | Όχι | Επιστρέφει μόνο γεγονότα που εκτελέστηκαν από αυτό το username. |
| ip | string | query | Όχι | Επιστρέφει μόνο γεγονότα από αυτή τη διεύθυνση IP. |
| crudType | string | query | Όχι | Επιστρέφει μόνο γεγονότα αυτού του τύπου: c, r, u, d, ή login. |
| resourceName | string | query | Όχι | Επιστρέφει μόνο γεγονότα για αυτόν τον πόρο, π.χ. User ή Moderator. |
| targetId | string | query | Όχι | Επιστρέφει μόνο γεγονότα των οποίων το επηρεαζόμενο αντικείμενο έχει αυτό το id. |
| target | string | query | Όχι | Ταύτιση υποσυμβολοσειράς χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα του επηρεαζόμενου αντικειμένου, π.χ. username ή email. |
| includeManagedTenants | boolean | query | Όχι | Επιστρέφει επίσης γεγονότα από tenants που διαχειρίζεται αυτός ο tenant. |

## Απάντηση

Επιστρέφει: `GetAuditLogsResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | Ο tenant για τον οποίο θα διαβαστούν τα audit logs.
final limit = 56; // int | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000.
final skip = 56; // int | Πόσα logs να παραλειφθούν, για σελιδοποίηση.
final order = ; // SORTDIR | Κατεύθυνση ταξινόμησης κατά τον χρόνο του γεγονότος. Προεπιλογή DESC (νεότερα πρώτα).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | Επιστρέφει μόνο γεγονότα που εκτελέστηκαν από αυτό το username.
final ip = ip_example; // String | Επιστρέφει μόνο γεγονότα από αυτή τη διεύθυνση IP.
final crudType = crudType_example; // String | Επιστρέφει μόνο γεγονότα αυτού του τύπου: c, r, u, d, ή login.
final resourceName = resourceName_example; // String | Επιστρέφει μόνο γεγονότα για αυτόν τον πόρο, π.χ. User ή Moderator.
final targetId = targetId_example; // String | Επιστρέφει μόνο γεγονότα των οποίων το επηρεαζόμενο αντικείμενο έχει αυτό το id.
final target = target_example; // String | Ταύτιση υποσυμβολοσειράς χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα του επηρεαζόμενου αντικειμένου, π.χ. username ή email.
final includeManagedTenants = true; // bool | Επιστρέφει επίσης γεγονότα από tenants που διαχειρίζεται αυτός ο tenant.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]