itslearningは、1EdTechによりLTI Advantage Completeプラットフォームとして認定されています。この認定は、LTI 1.3、Deep Linking 2.0、Names and Role Provisioning Services 2.0、およびAssignment and Grade Services 2.0を対象としています。詳細は[itslearningの1EdTech認定リスト](https://site.imsglobal.org/certifications?query=itslearning)をご覧ください。

itslearningはLTI Dynamic Registrationをドキュメント化していないため、FastCommentsの<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3設定ページ</a>で生成される登録URLはitslearningでは使用されません。接続は、設定値を手動で交換することによって確立されます:

1. itslearningサポートに登録を依頼し、FastCommentsのエンドポイントを提供します。
2. itslearningからClient ID、Deployment ID、およびプラットフォームのエンドポイントが返されます。
3. FastCommentsサポートが、お客様のFastCommentsアカウントにこれらの値を登録します。
4. システム管理者が、**Administration** > **Manage apps**の下にFastCommentsアプリを追加します。
5. 教員がコースプランにFastCommentsを追加します。

コース内の各FastCommentsアイテムには、LTIリソースリンクIDをキーとして、それぞれ専用のコメントスレッドが割り当てられます。