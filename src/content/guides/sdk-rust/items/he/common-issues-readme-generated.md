### שגיאות 401 Unauthorized

אם אתם מקבלים שגיאות 401 בעת שימוש ב-API המאומת:

1. **בדקו את מפתח ה-API שלכם**: ודאו שאתם משתמשים במפתח ה-API הנכון מלוח הבקרה של FastComments
2. **אמתו את מזהה הדייר (tenant ID)**: ודאו שמזהה הדייר תואם לחשבון שלכם
3. **פורמט מפתח ה-API**: יש להעביר את מפתח ה-API ב-Configuration:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### בעיות באסימוני SSO

אם אסימוני SSO אינם עובדים:

1. **השתמשו במצב מאובטח לסביבת הייצור**: תמיד השתמשו ב-`FastCommentsSSO::new_secure()` עם מפתח ה-API שלכם לסביבת הייצור
2. **בצד השרת בלבד**: צרו אסימוני SSO בשרת שלכם, לעולם אל תחשפו את מפתח ה-API ללקוחות
3. **בדקו את נתוני המשתמש**: ודאו שכל השדות הנדרשים (id, email, username) מסופקים

### שגיאות סביבת ריצה אסינכרונית

ה-SDK משתמש ב-tokio לפעולות אסינכרוניות. הקפידו:

1. להוסיף את tokio לתלויות שלכם:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. להשתמש בסביבת הריצה של tokio:
```rust
#[tokio::main]
async fn main() {
    // הקוד האסינכרוני שלכם כאן
}
```