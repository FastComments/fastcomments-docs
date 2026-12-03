एक urlId या domain से दूसरे में कमेंट्स, पेज और संबंधित रिकॉर्ड्स को स्थानांतरित करने वाली बैच जॉब कतार में डालता है।
"urlId" माइग्रेशन केवल सटीक urlId से मेल खाते हैं। "domain" माइग्रेशन हर urlId और url के भीतर मान को खोजते/बदलते हैं।
GET /api/v1/batch-jobs/{batchJobId} को पोल करें: एक बार पूरा होने पर इसमें प्रति-माइग्रेशन परिणाम और एक undoId होता है।

## पैरामीटर्स

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| migrateAPIPagesData | MigrateAPIPagesData | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/QueuePageMigrationJobAPIResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'migratePages उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");

auto migrateData = std::make_shared<MigrateAPIPagesData>();
migrateData->setPages({ U("https://example.com/blog/post-1"), U("https://example.com/blog/post-2") });
migrateData->setUrlId(U("url-id-9876"));

api->migratePages(tenantId, migrateData)
    .then([](std::shared_ptr<QueuePageMigrationJobAPIResponse> response) {
        if (response->getStatus() == U("success")) {
            std::wcout << U("Migration job queued") << std::endl;
        } else {
            std::wcerr << U("Failed to queue migration job") << std::endl;
        }
    })
    .wait();
[inline-code-end]