תבנית פוסט בודד שנוצרה ב-Theme Builder של Elementor מחליפה את תבנית הערכת העיצוב (theme) עבור הפוסטים שהיא חלה עליהם. אזור התגובות של ה-theme אינו חלק מתבנית של Elementor, ולכן התבנית זקוקה לווידג'ט Post Comments של Elementor. ה-Theme Builder והווידג'ט Post Comments דורשים Elementor Pro.

#### הוספת הווידג'ט Post Comments

1. בפאנל הניהול של WordPress, עברו אל `Elementor > Theme Builder`.
2. בחרו את תבנית הפוסט הבודד ולחצו על `Edit`. כדי ליצור תבנית, לחצו על סימן הפלוס ליד `Single Post`.
3. גררו את הווידג'ט `Post Comments` מפאנל הווידג'טים אל המקום שבו התגובות אמורות להופיע, למשל מתחת לווידג'ט `Post Content`.
4. בכרטיסיית `Content` של הווידג'ט, השאירו את `Skin` מוגדר כ-`Theme Comments` ואת `Source` מוגדר כ-`Current Post`.
5. לחצו על `Publish`. עבור תבנית חדשה, הוסיפו תנאי תצוגה שבוחר את הפוסטים שהתבנית חלה עליהם, ולחצו על `Save & Close`.

`Theme Comments` הוא ה-skin היחיד שיש לווידג'ט. הוא מפיק את תבנית התגובות של WordPress, אותה מחליף התוסף FastComments בווידג'ט של FastComments. כאשר `Source` מוגדר כ-`Current Post`, כל פוסט מציג את שרשור התגובות שלו. כאשר `Source` מוגדר כ-`Custom`, כל פוסט שמשתמש בתבנית מציג את השרשור של הפוסט היחיד שתבחרו.

פתחו פוסט שפורסם כדי לבדוק את התוצאה. הוסיפו רק ווידג'ט Post Comments אחד לתבנית, מכיוון שהתוסף מציג ווידג'ט תגובות אחד בכל עמוד.

#### אם התבנית אינה מוחלת

תבנית פוסט בודד חלה רק על פוסטים שמשתמשים ב-`Default Template` בהגדרות העמוד שלהם. פוסטים שמוגדרים כ-Canvas, Full Width או תבנית אחרת אינם משתמשים בה, גם אם הם עומדים בתנאי התצוגה ([יצירת תבנית פוסט בודד](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).