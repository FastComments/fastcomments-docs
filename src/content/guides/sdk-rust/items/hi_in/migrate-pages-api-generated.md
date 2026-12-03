एक बैच जॉब कतार में जोड़ता है जो कमेंट्स, पेजों और संबंधित रिकॉर्ड्स को एक urlId या डोमेन से दूसरे में स्थानांतरित करता है।
"urlId" माइग्रेशन केवल सटीक urlId से मेल खाते हैं। "domain" माइग्रेशन हर urlId और url के भीतर मान को खोजने/बदलने का काम करते हैं।
GET /api/v1/batch-jobs/{batchJobId} को पोल करें: एक बार यह पूरा हो जाता है, तो इसमें प्रति-माइग्रेशन परिणाम और एक undoId होता है।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| migrate_api_pages_data | models::MigrateApiPagesData | हाँ |  |

## प्रतिक्रिया

रिटर्न करता है: [`QueuePageMigrationJobApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/queue_page_migration_job_api_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'migrate_pages उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let page_migration = models::PageMigration {
    page_id: Some("blog/post-123".to_string()),
    page_url: Some("https://example.com/blog/post-123".to_string()),
    page_title: Some("10 Tips for Better Workflows".to_string()),
};

let migrate_data = models::MigrateApiPagesData {
    pages_to_migrate: vec![page_migration],
    add_page_id_to_url: Some(false),
};

let params = MigratePagesParams {
    tenant_id: "acme-corp-tenant".to_string(),
    migrate_api_pages_data: migrate_data,
};

let response = migrate_pages(&configuration, params).await?;

println!("Migration job queued: {:?}", response);
[inline-code-end]