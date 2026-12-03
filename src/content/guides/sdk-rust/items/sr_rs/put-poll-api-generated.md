Прикачите анкету на коментар или поставите комплетно стање анкете коју већ има.

Опције се упарују по id: опција послата са id постојеће опције задржава своје гласове (и преузима нову ознаку и позицију), опција послата без id се додаје, а постојеће опције које нису укључене у листу се уклањају заједно са гласовима даним на њих.

Ако се на анкети која има гласове не задржи ниједан постојећи id опције, сви гласови се бришу, тако да је за то потребно replaceVotes=true.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| comment_poll_put_input | models::CommentPollPutInput | Да |  |
| replace_votes | bool | Не |  |

## Одговор

Враћа: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Пример

[inline-code-attrs-start title = 'put_poll Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Коју функцију треба да градимо следећу?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Тамни режим".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Мобилна апликација".to_string()),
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