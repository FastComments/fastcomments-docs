Standardmäßig verfügt FastComments über eine trainierbare Spam-Erkennung.

Wenn Sie Kommentare moderieren und sie als **Spam** markieren oder Kommentare, die automatisch als **Spam** erkannt wurden, als **Not Spam** markieren, lernt das Spam-Erkennungssystem aus diesen Aktionen, um genauer zu bestimmen, was Sie als Spam betrachten.

Kommentare, die als **Spam** markiert wurden, werden nicht automatisch freigegeben, d. h. sie werden erst angezeigt, wenn sie explizit als **Not Spam** markiert wurden.

Die Spam-Erkennung kann über die Seite mit den Kommentar-Moderationseinstellungen deaktiviert werden.

### Verschiedene Spam-Erkennungsmethoden

FastComments unterstützt drei Möglichkeiten zur Erkennung von Spam:

1. Ein klassischer Naïve-Bayes-Klassifikator, der kontinuierlich trainiert wird und von allen FastComments.com-Tenants gemeinsam genutzt wird.
2. Ein klassischer Naïve-Bayes-Klassifikator, der kontinuierlich trainiert wird und auf Ihren Tenant **isoliert** ist.
3. Die Verwendung eines LLM (Large Language Model).

Jeder hat Zugriff auf die gemeinsam genutzten und isolierten Naïve-Bayes-Klassifikatoren.

Die LLM-Option kann auf der Seite mit den Kommentar-Moderationseinstellungen ausgewählt werden, wenn Sie den Flex-Tarif nutzen, der auf Basis der verwendeten Tokens abrechnet, oder den Unlimited-Tarif, der diese Funktion beinhaltet.

### Vertrauensfaktor

FastComments passt den Spam-Filter für einen Benutzer basierend darauf an, wie vertrauenswürdig er für die jeweilige Website ist.

Wenn Administratoren beispielsweise viele seiner Kommentare angepinnt haben, ist er wahrscheinlich ein sehr vertrauenswürdiger Benutzer. Oder wenn er seit langer Zeit Mitglied der Website ist und viele Kommentare verfasst hat, kann auch sein Vertrauensfaktor hoch sein.

### SSO

Kommentare, die von SSO-Benutzern gepostet werden, können als Spam eingestuft werden und werden entsprechend überprüft. Eine Ausnahme gilt, wenn der SSO-Benutzer dieselbe E-Mail-Adresse wie ein Tenant-Benutzer hat, der über eine oder mehrere der folgenden Berechtigungen verfügt:

- Account Owner
- Super Admin
- Comment Moderator Admin

Kommentare von SSO-Benutzern mit diesen Berechtigungen werden nicht auf Spam überprüft.

### Wiederholte Nachrichten

FastComments erkennt und verhindert wiederholte Nachrichten. Es erkennt auch wiederholte Nachrichten, die sehr ähnlich sind, um Spam zu verhindern. Dies kann nicht deaktiviert werden, da es verhindert, dass unsere Plattform für Missbrauch genutzt wird. Wenn Sie einen hohen Vertrauensfaktor haben, wird dieser bei der Verhinderung wiederholter Nachrichten berücksichtigt.