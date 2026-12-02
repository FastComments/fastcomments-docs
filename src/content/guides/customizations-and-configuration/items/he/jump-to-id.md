[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

הגדירו את *jumpToId* ל-id של תגובה כדי לגלול לתגובה זו בעת טעינת הווידג'ט. הווידג'ט טוען את העמוד שבו נמצאת התגובה, ומרחיב את התשובות שמעליה אם הן מקופלות.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'גלילה לתגובה'; code-example-end]

כדי לפתוח גם את תיבת התשובה של אותה תגובה ולמקם בה את הסמן, הגדירו את *openReply* ל-true:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'פתיחת תיבת התשובה של תגובה'; code-example-end]

ל-*openReply* אין השפעה ללא *jumpToId*. תיבת התשובה לא תיפתח אם לא ניתן להגיב לתגובה, למשל כאשר התגובה נעולה, השרשור סגור, או שהווידג'ט במצב קריאה בלבד.