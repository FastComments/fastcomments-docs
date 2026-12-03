एक बैच जॉब कतार में डालता है जो एक migrate-pages जॉब के हर माइग्रेशन को उल्टा (नवीनतम पहले) करता है। 90 दिनों तक उपलब्ध।
माइग्रेशन के बाद बदले गए रिकॉर्ड को नहीं छेड़ा जाता, इसलिए बाद का संपादन कभी अधिलेखित नहीं होता।
पुनर्स्थापित/छोड़े गए की गिनती के लिए GET /api/v1/batch-jobs/{batchJobId} को पोल करें।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| undoId | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'undoPageMigrations उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t undoId = U("migration-undo-5f4d3c2b1a");

api->undoPageMigrations(tenantId, undoId)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Undo migration job queued") << std::endl;
        } else {
            std::wcout << U("Failed to queue undo job") << std::endl;
        }
    })
    .wait();
[inline-code-end]