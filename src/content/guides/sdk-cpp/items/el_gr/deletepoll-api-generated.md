Αφαιρεί μια δημοσκόπηση από το σχόλιό της, μαζί με κάθε ψήφο που έχει καταχωρηθεί σε αυτήν. Το ίδιο το σχόλιο παραμένει ανέγγιχτο.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| commentId | string | Ναι |  |

## Απάντηση

Επιστρέφει: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα deletePoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-9f8e7d6c");

api->deletePoll(tenantId, commentId)
    .then([](std::shared_ptr<APIEmptyResponse> response) {
        if (response) {
            std::cout << U("Poll deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll") << std::endl;
        }
    })
    .wait();
[inline-code-end]