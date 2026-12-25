Agent kodujący, taki jak Claude Code, Cursor czy asystent oparty na MCP, może skonfigurować FastComments za Ciebie, bez konieczności wypełniania formularza rejestracyjnego. Jest to przydatne, gdy prosisz agenta o „dodanie komentarzy do mojej strony", a nie masz jeszcze konta.

### Jak to działa

1. Agent tworzy nowe konto i otrzymuje klucz API oraz link do przejęcia konta (claim link). Klucz API działa od razu, więc agent może skonfigurować konto i zainstalować widżet na Twojej stronie.
2. Agent przekazuje Ci link do przejęcia konta. Otwórz go w przeglądarce, zaloguj się lub utwórz konto i potwierdź przejęcie. Konto jest wtedy Twoje: zarządzasz nim, jego rozliczeniami i kluczami API z poziomu panelu. Strona wyświetla klucz API, którym dysponuje agent, dzięki czemu możesz go unieważnić, jeśli nie chcesz, aby agent — lub ktoś, kto nim zarządza — miał nadal dostęp.
3. Jeśli nikt nie otworzy linku do przejęcia konta w ciągu 72 godzin, konto i jego klucz zostaną usunięte. Poproś agenta o utworzenie nowego.

Do momentu przejęcia konto ma takie same limity jak zwykły darmowy okres próbny, z wyjątkiem kredytów API: otrzymuje 5 000 miesięcznie.

### Jeśli masz już konto

Każda nazwa użytkownika posiada jedno konto. Jeśli otworzysz link do przejęcia konta będąc zalogowanym na istniejące konto, strona pozwoli Ci wybrać:

- **Dołącz do mojego konta** sprawia, że nowe konto staje się zarządzaną dzierżawą (tenant) konta, na które jesteś zalogowany. Wymaga to płatnego planu z white labelingiem, a użycie nowej dzierżawy jest rozliczane na Twoje konto.
- **Wyloguj się i przejmij innym kontem** wylogowuje Cię i przenosi z powrotem na stronę przejęcia, abyś mógł przejąć konto inną nazwą użytkownika.

### Dla twórców agentów

Instrukcje dla agentów na [fastcomments.com/agents.md](https://fastcomments.com/agents.md) opisują wywołanie tworzące konto, pola w odpowiedzi oraz sposób przekazania linku do przejęcia konta osobie, dla której pracujesz. Wywołanie nie wymaga klucza API i jest ograniczone limitem żądań na adres IP.