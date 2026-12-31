אפשרויות העיצוב והווידג'ט מתוארות ב-[תיעוד ההתאמה האישית](/guide-customizations-and-configuration.html).

אפשרויות שנקבעות בקוד נכנסות לאובייקט שבתוך `window.fcConfigs` ב-Smart Snippet, לצד `tenantId`. אפשרויות שאינן דורשות קוד ניתנות להגדרה ב-[ממשק התאמה אישית של הווידג'ט](https://fastcomments.com/auth/my-account/customize-widget), ללא עריכת ה-snippet.

## רקעים כהים

הווידג'ט מזהה רקע כהה של הדף ועובר לטקסט בהיר. אם הזיהוי אינו תואם לעיצוב הבלוג, קבעו את `hasDarkBackground` בקוד. ראו [תמיכה ברקעים כהים](/guide-customizations-and-configuration.html#has-dark-background).

## CSS מותאם אישית

הווידג'ט מוצג בתוך iframe, ולכן הגדרות העיצוב של הבלוג ב-DropInBlog וה-CSS של האתר שלכם אינן חלות עליו. הוסיפו סגנונות עבור הווידג'ט תחת `Custom CSS` בממשק התאמה אישית של הווידג'ט, או העבירו אותם באמצעות האפשרות `customCSS`. ראו [עיצוב מותאם אישית](/guide-customizations-and-configuration.html#custom-css).