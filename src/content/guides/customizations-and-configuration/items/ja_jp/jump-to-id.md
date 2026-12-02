[related-parameter-start name = 'jumpToId'; type = 'string'; related-parameter-end]

*jumpToId* にコメントの id を設定すると、ウィジェットの読み込み時にそのコメントへスクロールします。ウィジェットはそのコメントがあるページを読み込み、返信が折りたたまれている場合はその上の返信を展開します。

[code-example-start config = {jumpToId: 'some-comment-id'}; linesToHighlight = [6]; title = 'コメントへのスクロール'; code-example-end]

さらにそのコメントの返信ボックスを開き、カーソルをそこに置くには、*openReply* を true に設定します:

[code-example-start config = {jumpToId: 'some-comment-id', openReply: true}; linesToHighlight = [6, 7]; title = 'コメントの返信ボックスを開く'; code-example-end]

*openReply* は *jumpToId* なしでは効果がありません。コメントに返信できない場合、例えばコメントがロックされている、スレッドが閉じている、またはウィジェットが読み取り専用の場合は、返信ボックスは開きません。