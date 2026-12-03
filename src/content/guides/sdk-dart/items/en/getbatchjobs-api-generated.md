The tenant's batch jobs (imports, exports, page migrations...), newest first.

## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| type | string | query | No | Only jobs of this type, for example migrate-pages. |
| status | string | query | No | Only jobs in this status: requested, running, success or failed. |
| skip | integer | query | No | How many jobs to skip, for paging. |

## Response

Returns: `GetBatchJobsAPIResponse`

## Example

[inline-code-attrs-start title = 'getBatchJobs Example'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | Only jobs of this type, for example migrate-pages.
final status = status_example; // String | Only jobs in this status: requested, running, success or failed.
final skip = 56; // int | How many jobs to skip, for paging.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]
