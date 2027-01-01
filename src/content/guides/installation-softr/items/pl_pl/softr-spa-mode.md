Aplikacje Softr Classic mają tryb aplikacji jednostronicowej (SPA) w sekcji `Settings`, `Advanced`. Domyślnie jest wyłączony. Gdy jest włączony, aplikacja przechodzi między stronami bez przeładowywania całej strony.

W trybie SPA kod w nagłówku i stopce na poziomie aplikacji uruchamia się tylko raz, przy pierwszym załadowaniu strony. Zachowaj kod FastComments w bloku Custom Code każdej strony i nie przenoś go do ustawień niestandardowego kodu na poziomie aplikacji.

Skrypt FastComments usuwa widżet, gdy jego element jest usuwany ze strony, więc fragmenty kodu w tym przewodniku nie wymagają kodu czyszczącego.