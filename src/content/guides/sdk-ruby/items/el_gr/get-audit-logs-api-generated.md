## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι | Ο tenant για τον οποίο θα διαβαστούν τα audit logs. |
| limit | integer | query | Όχι | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000. |
| skip | integer | query | Όχι | Πόσα logs να παραλειφθούν, για σελιδοποίηση. |
| order | string | query | Όχι | Κατεύθυνση ταξινόμησης κατά τον χρόνο του συμβάντος. Προεπιλογή DESC (νεότερα πρώτα). |
| after | integer | query | Όχι |  |
| before | integer | query | Όχι |  |
| username | string | query | Όχι | Επιστρέφει μόνο συμβάντα που εκτελέστηκαν από αυτό το username. |
| ip | string | query | Όχι | Επιστρέφει μόνο συμβάντα από αυτή τη διεύθυνση IP. |
| crudType | string | query | Όχι | Επιστρέφει μόνο συμβάντα αυτού του τύπου: c, r, u, d ή login. |
| resourceName | string | query | Όχι | Επιστρέφει μόνο συμβάντα για αυτόν τον πόρο, π.χ. User ή Moderator. |
| targetId | string | query | Όχι | Επιστρέφει μόνο συμβάντα των οποίων το επηρεαζόμενο αντικείμενο έχει αυτό το id. |
| target | string | query | Όχι | Αντιστοίχιση υποσυμβολοσειράς χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα του επηρεαζόμενου αντικειμένου, π.χ. username ή email. |
| includeManagedTenants | boolean | query | Όχι | Επιστρέφει επίσης συμβάντα από tenants που διαχειρίζεται αυτός ο tenant. |

## Απάντηση

Επιστρέφει: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | Ο tenant για τον οποίο θα διαβαστούν τα audit logs.
opts = {
  limit: 56, # Integer | Πόσα logs να επιστραφούν. Μέγιστο 10000, προεπιλογή 1000.
  skip: 56, # Integer | Πόσα logs να παραλειφθούν, για σελιδοποίηση.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Κατεύθυνση ταξινόμησης κατά τον χρόνο του συμβάντος. Προεπιλογή DESC (νεότερα πρώτα).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Επιστρέφει μόνο συμβάντα που εκτελέστηκαν από αυτό το username.
  ip: 'ip_example', # String | Επιστρέφει μόνο συμβάντα από αυτή τη διεύθυνση IP.
  crud_type: 'crud_type_example', # String | Επιστρέφει μόνο συμβάντα αυτού του τύπου: c, r, u, d ή login.
  resource_name: 'resource_name_example', # String | Επιστρέφει μόνο συμβάντα για αυτόν τον πόρο, π.χ. User ή Moderator.
  target_id: 'target_id_example', # String | Επιστρέφει μόνο συμβάντα των οποίων το επηρεαζόμενο αντικείμενο έχει αυτό το id.
  target: 'target_example', # String | Αντιστοίχιση υποσυμβολοσειράς χωρίς διάκριση πεζών/κεφαλαίων στην ετικέτα του επηρεαζόμενου αντικειμένου, π.χ. username ή email.
  include_managed_tenants: true # Boolean | Επιστρέφει επίσης συμβάντα από tenants που διαχειρίζεται αυτός ο tenant.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]