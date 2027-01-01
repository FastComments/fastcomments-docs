これらの手順はAdvanced Website Builder向けです。ウィジェットを1つのページに追加します。

1. `Website`、次に`Overview`に移動し、Advancedビルダーでデザインを開きます。
2. コメントを表示したいページを開きます。
3. 左パネルの`+`アイコンをクリックして、Elementsモーダルを開きます。
4. `Advanced blocks`の下で、`HTML`をコメントを表示したいキャンバス上の場所にドラッグします。
5. HTMLブロックを選択し、右パネルの`Configure`をクリックします。
6. `Code`タブを開き、[FastCommentsコード](#beehiiv-code)を貼り付けます。
7. `Save`をクリックしてキャンバスに戻ります。
8. `Publish`の横にある矢印をクリックし、`Preview draft site`を選択してページを確認します。
9. `Publish`をクリックし、次に`Publish to live site`をクリックします。

beehiivでは、HTMLブロックの内容が単一のコンテナ`div`で始まる必要があります。FastCommentsコードはこの要件を満たしています。コンテナの外に要素を追加しないでください。

インタラクティブな要素はエディター内では動作しません。ウィジェットはプレビューまたは公開サイトで確認してください。