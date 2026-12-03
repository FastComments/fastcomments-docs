टेनेंट की बैच जॉब्स (इम्पोर्ट्स, एक्सपोर्ट्स, पेज माइग्रेशन...), नवीनतम पहले।

## पैरामीटर्स

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| options | GetBatchJobsOptions | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'getBatchJobs उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJobs(
  tenantId = "my-tenant-123"
)

if response.isSome:
  for job in response.get().jobs:
    echo "Job ID: ", job.id
else:
  echo "No batch jobs found"
[inline-code-end]