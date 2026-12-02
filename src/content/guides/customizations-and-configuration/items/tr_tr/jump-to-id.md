[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

Widget yüklendiğinde o yoruma kaydırmak için *jumpToId* değerini bir yorumun kimliğine (id) ayarlayın. Widget, yorumun bulunduğu sayfayı yükler ve yanıtlar daraltılmışsa üzerindeki yanıtları genişletir.

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'Bir Yoruma Kaydırma'; code-example-end]

Ayrıca o yorumun yanıt kutusunu açmak ve imleci içine yerleştirmek için *openReply* değerini true olarak ayarlayın:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'Bir Yorumun Yanıt Kutusunu Açma'; code-example-end]

*openReply*, *jumpToId* olmadan hiçbir etkiye sahip değildir. Yorum yanıtlanamıyorsa yanıt kutusu açılmaz; örneğin yorum kilitliyken, iş parçacığı kapatılmışken veya widget salt okunur moddayken.