Bir ankete yorum ekleyin veya zaten sahip olduğu anketin tüm durumunu ayarlayın.

Seçenekler id'ye göre eşleştirilir: mevcut bir seçeneğin id'siyle gönderilen seçenek oylarını korur (yeni etiketi ve konumu alır), id olmadan gönderilen seçenek eklenir ve listede yer almayan mevcut seçenekler üzerinde verilen oylarla birlikte kaldırılır.

Oy almış bir ankette mevcut seçenek id'lerinin hiçbirini tutmamak, tüm oyları siler, bu nedenle replaceVotes=true olması gerekir.

## Parametreler

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| comment_poll_put_input | models::CommentPollPutInput | Yes |  |
| replace_votes | bool | No |  |

## Yanıt

Döndürür: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Örnek

[inline-code-attrs-start title = 'put_poll Örneği'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Dark mode".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Mobile app".to_string()),
                order: Some(2),
            },
        ]),
        ..Default::default()
    },
    replace_votes: Some(true),
};

let response: SavePollResponse = put_poll(&configuration, params).await?;
println!("Saved poll with status: {:?}", response.status);
[inline-code-end]