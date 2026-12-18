FastCommentsは、CanvasでのLTI 1.3 Dynamic Registrationにも対応しています。Developer Keyを作成してClient IDを手動でコピーする代わりに、CanvasがFastCommentsを自動的に登録し、登録コードによってFastCommentsアカウントと連携されます。

#### 登録コードの取得

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">FastCommentsのLTI 1.3設定ページ</a>にアクセスします。
2. **Platform**を**Auto-detect**のままにして、**Generate URL**をクリックします。
3. 表示されたURLを控えておきます。コードはURLの末尾の部分です。コードは生成後30分で失効し、一度しか使用できません。

#### CanvasへのFastCommentsの登録

1. Canvasに管理者としてログインし、**Admin** > お使いのアカウント > **Apps** > **Manage**に移動します。
2. **Install a New App**をクリックし、**Dynamic Registration**を選択して、以下の**Dynamic Registration URL**を入力します:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. CanvasにFastCommentsの画面が開き、登録コードの入力を求められます。前のステップのURL(または末尾のコードのみ)を貼り付けて、**Connect**をクリックします。
4. Canvasでアプリを確認し、インストールを完了します。FastCommentsは**Assignment View**、**Rich Content Editor**、**Link Selection**(モジュール項目)のプレースメントと**Public**プライバシーレベルを要求するため、氏名、メールアドレス、アバターは学生と教員のサインインに使用されます。

新しい設定は<a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastCommentsのCanvas LTIページ</a>に表示され、Developer Keyで作成した設定と同じ方法で起動できます。「[コースへの追加](#canvas-lms-add-to-course)」に進んでください。

コードの画面で「コードが見つかりません」と表示された場合は、コードが失効しているか、すでに使用済みです。新しいURLを生成して、もう一度お試しください。