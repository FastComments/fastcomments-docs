מדריך זה מוסיף את ווידג'ט התגובות החיות של FastComments לאתר תיעוד הבנוי עם MkDocs.

MkDocs אינו כולל מערכת תגובות. הווידג'ט מתווסף באמצעות ההגדרה `theme.custom_dir`, שמחליפה תבניות נושא בודדות מתיקיה בפרויקט שלכם. הנושא המותקן אינו נערך.

ההוראות תלויות בנושא שהוגדר ב-`mkdocs.yml`:

- עבור Material for MkDocs (`name: material`), התחילו ב-[שלב 1: הגדרת תיקיית ה-Overrides](#mkdocs-material-step-1).
- עבור הנושאים הכלולים ב-MkDocs (`name: mkdocs` ו-`name: readthedocs`), ראו [הוספת תגובות לנושאים mkdocs ו-readthedocs](#mkdocs-built-in-themes).

מתחזקי Material for MkDocs הודיעו שהנושא יגיע לסוף חייו ב-5 במאי 2027 ([שינויים עתידיים](https://zensical.org/upcoming-changes/#material-for-mkdocs)). השלבים במדריך זה חלים על גרסה 9.

מדריך זה דורש חשבון FastComments. [ניתן ליצור חשבון כאן.](https://fastcomments.com/auth/tenant-signup?packageId=flex)