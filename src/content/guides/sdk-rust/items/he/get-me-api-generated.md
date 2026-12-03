מזהה את פרטי ההתחברות בשימוש: הטננט שאליו הם שייכים ו, עבור אסימוני OAuth, המשתמש שאישר אותם.
אינטגרציות משתמשות בכך כדי לבדוק חיבור ולתת לו תווית.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |

## תשובה

מחזיר: [`GetMeResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_me_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_me'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn demo() -> Result<(), Error> {
    let params = GetMeParams {
        tenant_id: String::from("acme-corp-tenant"),
    };

    let me_response: GetMeResponse = get_me(&configuration, params).await?;

    println!("{:?}", me_response);

    Ok(())
}
[inline-code-end]