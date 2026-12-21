[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations/:undoId/undo'; creditsCost = 1; creditsVary = true; api-resource-header-end]

यह रूट एक [`POST /api/v1/pages/migrations`](#pages-migrations-post) जॉब के सभी माइग्रेशन को उलट देता है। पूरे हुए माइग्रेशन जॉब से `undoId` प्राप्त करें [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) के माध्यम से। एक `undoId` का उपयोग 90 दिनों तक किया जा सकता है, और केवल एक बार।

अनडू एक बैच जॉब के रूप में चलता है, उसी तरह जैसे माइग्रेशन, और रिस्पॉन्स में उसका `batchJobId` होता है। जॉब पूरा होने पर, उसका `pageMigrationUndoResult` रिपोर्ट करता है:

- `restored`: रिकॉर्ड्स जो माइग्रेशन से पहले की अपनी मूल वैल्यू में वापस रख दिए गए।
- `skipped`: रिकॉर्ड्स जिन्हें छोड़ दिया गया क्योंकि वे माइग्रेशन के बाद बदल गए थे, या अब मौजूद नहीं हैं। बाद का कोई संपादन कभी ओवरराइट नहीं किया जाता।
- `notRestorable`: रिकॉर्ड्स जिन्हें माइग्रेशन ने दो पेजों को मर्ज करते समय, या डुप्लिकेट पेज रिएक्ट्स हटाते समय डिलीट कर दिया था। इन्हें वापस लाया नहीं जा सकता।

माइग्रेशन सबसे नए से पहले उलटे जाते हैं, इसलिए `a` से `b` और फिर `b` से `c` जैसी श्रृंखला वापस `a` तक अनवाउंड हो जाती है। जो माइग्रेशन जॉब बीच में विफल हो गया था, उसे भी अनडू किया जा सकता है, जो विफल होने से पहले किए गए परिवर्तनों को उलट देता है।

अनडू को क्यू में डालने पर कुछ खर्च नहीं होता। जॉब पूरा होने पर प्रत्येक `1000` रिस्टोर किए गए रिकॉर्ड्स पर `1` क्रेडिट खर्च होता है, न्यूनतम `1`।

[inline-code-attrs-start title = 'Undo Page Migrations cURL उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations/my-undo-id/undo?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations रिक्वेस्ट स्ट्रक्चर'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Undo Page Migrations रिस्पॉन्स स्ट्रक्चर'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface UndoPageMigrationsResponse {
    status: 'success' | 'failed'
    /**
     * Included on failure.
     * undo-not-found (404): no migration has this undoId, or it is older than 90 days.
     * already-undone (409) and undo-in-progress (409): the migration has been undone, or an undo of it is queued or running.
     **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'undo-not-found' | 'already-undone' | 'undo-in-progress' | 'internal'
    /** Included on failure. **/
    reason?: string
    /** Pass to GET /api/v1/batch-jobs/:id for progress and the result. **/
    batchJobId?: string
}
[inline-code-end]