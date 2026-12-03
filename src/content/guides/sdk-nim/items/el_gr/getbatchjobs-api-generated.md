Οι εργασίες δέσμης (batch jobs) του tenant (εισαγωγές, εξαγωγές, μετακινήσεις σελίδων...), από τις νεότερες προς τις παλαιότερες.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| options | GetBatchJobsOptions | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[GetBatchJobsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_batch_jobs_api_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getBatchJobs'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getBatchJobs(
  tenantId = "my-tenant-123"
)

if response.isSome:
  for job in response.get().jobs:
    echo "Job ID: ", job.id
else:
  echo "Δεν βρέθηκαν εργασίες δέσμης"
[inline-code-end]