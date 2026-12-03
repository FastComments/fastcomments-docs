## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| urlId | string | query | Ναι |  |
| sso | string | query | Όχι |  |
| includeUserInfo | string | query | Όχι | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδοχή μόνο του "public", το οποίο παραλείπει τα ιδιωτικά προφίλ. |

## Απάντηση

Επιστρέφει: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v2_page_reacts.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_v2_page_reacts'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | Όταν οριστεί, επιστρέφει τους χρήστες για κάθε react id (avatars και ονόματα χρηστών). Γίνεται αποδοχή μόνο του \"public\", το οποίο παραλείπει τα ιδιωτικά προφίλ.
}

begin
  
  result = api_instance.get_v2_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v2_page_reacts: #{e}"
end
[inline-code-end]