FastCommentsは、CanvasでのLTI 1.3 Dynamic Registrationにも対応しています。Developer Keyを作成してClient IDを手動でコピーする代わりに、CanvasがFastCommentsを自動的に登録し、登録コードによってFastCommentsアカウントと連携されます。

#### 登録コードの取得

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">FastCommentsのLTI 1.3設定ページ</a>にアクセスします。
2. **Platform**を**Auto-detect**のままにして、**Generate URL**をクリックします。
3. 表示されたURLを控えておきます。コードはURLの末尾部分です。生成から30分で有効期限が切れ、1回のみ使用できます。

#### CanvasへのFastCommentsの登録

1. Canvasに管理者としてログインし、**Admin** > お使いのアカウント > **Apps** > **Manage**に移動します。
2. **Install a New App**をクリックし、**Dynamic Registration**を選択して、次の**Dynamic Registration URL**を入力します:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. CanvasにFastCommentsの画面が開き、登録コードの入力を求められます。前の手順のURL(または末尾のコードのみ)を貼り付けて、**Connect**をクリックします。
4. Canvasでアプリを確認し、インストールを完了させます。FastCommentsは**Assignment View**と**Rich Content Editor**のプレースメント、および**Public**のプライバシーレベルを要求するため、学生と教師のサインインに名前、メールアドレス、アバターが使用されます。

新しい設定は<a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastCommentsのCanvas LTIページ</a>に表示され、Developer Keyで作成した設定と同じ方法で起動できます。引き続き[コースへの追加](#canvas-lms-add-to-course)に進んでください。

コード画面で「コードが見つかりません」と表示された場合は、コードの有効期限が切れているか、すでに使用されています。新しいURLを生成して、もう一度お試しください。