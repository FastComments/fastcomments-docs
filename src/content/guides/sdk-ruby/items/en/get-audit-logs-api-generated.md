## Parameters

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes | The tenant to read audit logs for. |
| limit | integer | query | No | How many logs to return. Max 10000, defaults to 1000. |
| skip | integer | query | No | How many logs to skip, for paging. |
| order | string | query | No | Sort direction on the event time. Defaults to DESC (newest first). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Only return events performed by this username. |
| ip | string | query | No | Only return events from this IP address. |
| crudType | string | query | No | Only return events of this type: c, r, u, d, or login. |
| resourceName | string | query | No | Only return events for this resource, e.g. User or Moderator. |
| targetId | string | query | No | Only return events whose affected object has this id. |
| target | string | query | No | Case-insensitive substring match on the affected object's label, e.g. a username or email. |
| includeManagedTenants | boolean | query | No | Also return events from tenants this tenant manages. |

## Response

Returns: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Example

[inline-code-attrs-start title = 'get_audit_logs Example'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | The tenant to read audit logs for.
opts = {
  limit: 56, # Integer | How many logs to return. Max 10000, defaults to 1000.
  skip: 56, # Integer | How many logs to skip, for paging.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Sort direction on the event time. Defaults to DESC (newest first).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Only return events performed by this username.
  ip: 'ip_example', # String | Only return events from this IP address.
  crud_type: 'crud_type_example', # String | Only return events of this type: c, r, u, d, or login.
  resource_name: 'resource_name_example', # String | Only return events for this resource, e.g. User or Moderator.
  target_id: 'target_id_example', # String | Only return events whose affected object has this id.
  target: 'target_example', # String | Case-insensitive substring match on the affected object's label, e.g. a username or email.
  include_managed_tenants: true # Boolean | Also return events from tenants this tenant manages.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]
