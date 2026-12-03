Bir anketi bir yoruma ekleyin veya zaten sahip olduğu anketin tüm durumunu ayarlayın.

Seçenekler id ile eşleştirilir: mevcut bir seçeneğin id'si ile gönderilen seçenek oylarını korur (ve yeni etiket ile konumu alır), id olmadan gönderilen seçenek eklenir ve listede yer almayan mevcut seçenekler üzerinde verilen oylarla birlikte kaldırılır.

Oy almış bir ankette mevcut seçenek id'lerinin hiçbirini tutmamak, tümünü siler, bu nedenle replaceVotes=true gereklidir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| commentId | string | Evet |  |
| commentPollPutInput | CommentPollPutInput | Hayır |  |
| replaceVotes | bool | Hayır |  |

## Yanıt

Döndürür: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Örnek

[inline-code-attrs-start title = 'putPoll Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]