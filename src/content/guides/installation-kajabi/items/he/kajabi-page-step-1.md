דפי אתר ודפי נחיתה של Kajabi תומכים בבלוק Custom Code. Kajabi מריץ JavaScript בבלוק זה כאשר הוא עטוף בתגי `<script>`, כפי שקטע הקוד של FastComments כולל.

1. מה-Dashboard, פתחו את הכרטיסייה `Website` ופתחו את הדף בעורך הדפים. דפי נחיתה מופיעים תחת `Website` > `Landing Pages`.
2. פתחו את המקטע שבו התגובות אמורות להופיע ולחצו על `Add block`.
3. בחרו `Custom Code`.
4. הדביקו את הקוד הבא בשדה `Code`.
5. שמרו את הדף.

[code-example-start config = {}; title = 'קוד תגובות לדף Kajabi'; isFunctional = false; code-example-end]

לכל דף יש מוטבע תגובות משלו, המזוהה לפי כתובת הדף.

אל תדביקו את קטע הקוד באזור `Custom Code` שבכרטיסיית `Settings` של הדף. Kajabi אינו מקבל תגי `<script>` בשדה זה.