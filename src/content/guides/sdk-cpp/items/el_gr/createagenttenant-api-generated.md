Δημιουργεί έναν νέο δοκιμαστικό λογαριασμό για έναν πράκτορα AI χωρίς ανθρώπινη εγγραφή. Δεν απαιτείται κλειδί API για την κλήση αυτού.

Η απάντηση περιέχει το tenant id, ένα κλειδί API που λειτουργεί άμεσα με το REST API και τον
MCP server, καθώς και ένα URL διεκδίκησης. Δώστε το URL διεκδίκησης στον άνθρωπο για τον οποίο εργάζεστε: ανοίγοντάς το ενώ είναι συνδεδεμένος στο FastComments, ο λογαριασμός συνδέεται με αυτόν. Οι μη διεκδικημένοι λογαριασμοί, και τα κλειδιά τους, διαγράφονται 72 ώρες μετά τη δημιουργία. Μέχρι να διεκδικηθεί, ο λογαριασμός έχει τα τυπικά όρια δοκιμαστικής περιόδου.

## Παράμετροι

| Name | Type | Required | Description |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | Yes |  |

## Απάντηση

Επιστρέφει: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα createAgentTenant'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **Σημείωση:** Τα ονόματα των mutator/accessor της απάντησης παραπάνω (π.χ. `getTenantId`) ενδέχεται να διαφέρουν ανάλογα με το SDK που έχετε δημιουργήσει — παρακαλούμε επαληθεύστε το με βάση τον τοπικό ορισμό της κλάσης `CreateAgentTenantResponse`.
[inline-code-end]