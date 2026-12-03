## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| bulkCreateHashTagsBody | BulkCreateHashTagsBody | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/BulkCreateHashTagsResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'addHashTagsBulk उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = "5a2c4104e4b0e4f8a9c1d2e3";

const bulkCreateHashTagsBody: BulkCreateHashTagsBody = {
  tags: [
    { name: "javascript", description: "JavaScript से संबंधित टिप्पणियाँ" },
    { name: "announcements" }
  ]
};

const response: BulkCreateHashTagsResponse = await addHashTagsBulk(tenantId, bulkCreateHashTagsResponsePlaceholder);

const responseTyped: BulkCreateHashTagsResponse = response;

console.log(response.status);
[inline-code-end]