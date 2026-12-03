Δημιουργεί έναν νέο δοκιμαστικό λογαριασμό για έναν AI agent χωρίς ανθρώπινη εγγραφή. Δεν απαιτείται κλειδί API για την κλήση αυτού.

Η απάντηση περιέχει το tenant id, ένα κλειδί API που λειτουργεί αμέσως με το REST API και τον MCP server, καθώς και ένα URL διεκδίκησης (claim URL). Δώστε το claim URL στον άνθρωπο για τον οποίο εργάζεστε: ανοίγοντάς το ενώ είναι συνδεδεμένος στο FastComments, ο λογαριασμός συνδέεται με αυτόν. Οι μη διεκδικημένοι λογαριασμοί, μαζί με τα κλειδιά τους, διαγράφονται 72 ώρες μετά τη δημιουργία. Μέχρι να διεκδικηθεί, ο λογαριασμός έχει τα τυπικά όρια της δοκιμαστικής περιόδου.

## Απάντηση

Επιστρέφει: `CreateAgentTenantResponse`

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα createAgentTenant'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]