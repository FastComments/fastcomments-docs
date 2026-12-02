Pantheons Global CDN speichert vollständige Seiten im Cache. FastComments funktioniert damit ohne Cache-Regeln oder Ausschlüsse, sowohl auf WordPress als auch auf Drupal.

#### Anonyme Besucher

Das WordPress-Plugin und das Drupal-Modul geben ein Container-Element und ein Skript aus, das von `cdn.fastcomments.com` lädt und `FastCommentsUI` aufruft. Kommentare werden im Browser des Besuchers geladen, nicht in das HTML gerendert. Die Widget-Konfiguration auf der Seite ist für jeden anonymen Besucher einer Seite identisch, daher sind gecachte Seiten für alle anonymen Besucher korrekt, und neue Kommentare erscheinen, ohne den Cache zu leeren.

Das Drupal-Modul fügt seiner Ausgabe außerdem den `user`-Cache-Kontext und das `config:fastcomments.settings`-Cache-Tag hinzu, sodass Drupals eigener Render-Cache das Widget pro Benutzer variiert und es ungültig macht, wenn die Moduleinstellungen gespeichert werden.

#### Angemeldete Benutzer und SSO

Bei aktiviertem SSO enthält das Seiten-HTML die SSO-Payload des angemeldeten Benutzers. Die Global CDN speichert keine Anfragen im Cache, die ein Session-Cookie mit sich führen. Pantheons Liste der Cache-busting-Cookie-Muster umfasst ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, was Drupals `SESS`- und `SSESS`-Session-Cookies entspricht.
- `wordpress[A-Za-z0-9_]*`, was WordPress' `wordpress_logged_in_`-Cookie entspricht.

Anfragen von angemeldeten Benutzern umgehen den Cache, sodass eine SSO-Payload niemals in einer gecachten Seite gespeichert oder einem anderen Besucher bereitgestellt wird. Die Cookie-Liste wird von Pantheon für die gesamte Plattform festgelegt und kann nicht pro Website geändert werden.

#### Leeren des Caches

Leeren Sie den Cache einer Umgebung, nachdem Sie FastComments auf ihr aktiviert, konfiguriert oder entfernt haben:

- Öffnen Sie im Site Dashboard die Umgebung und klicken Sie auf `Clear Caches`. Dies leert die Caches der Umgebung und die Global CDN.
- Mit Terminus:

[inline-code-attrs-start title = 'Live-Cache leeren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Bei der Bereitstellung auf Live über das Dashboard leert die Option `Clear Caches` den Cache als Teil der Bereitstellung. Im FastComments-Dashboard vorgenommene Widget-Anpassungen erfordern kein Leeren des Caches, da das Widget sie im Browser lädt.