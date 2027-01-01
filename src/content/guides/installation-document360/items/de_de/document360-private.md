Die Einstellungen `Private` und `Mixed` für den Leserzugriff in Document360 steuern, wer einen Artikel öffnen kann. Sie steuern keinen Zugriff auf die Kommentare des Artikels, die in FastComments gespeichert werden. Standardmäßig sind Kommentardaten in FastComments öffentlich verfügbar.

Der Code in dieser Anleitung übergibt den angemeldeten Document360-Leser nicht an FastComments. Leser einer privaten Wissensdatenbank kommentieren auf dieselbe Weise wie Leser einer öffentlichen.

FastComments kann Kommentatoren über Single Sign-On (SSO) authentifizieren und das Lesen und Schreiben von Kommentaren auf SSO-Benutzer beschränken. Sicheres SSO erfordert einen Server, der für jeden Benutzer eine signierte Nutzlast erstellt. FastComments bietet keine fertige SSO-Integration für Document360.

Siehe die [SSO-Dokumentation](/guide-customizations-and-configuration.html#sso) und [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).