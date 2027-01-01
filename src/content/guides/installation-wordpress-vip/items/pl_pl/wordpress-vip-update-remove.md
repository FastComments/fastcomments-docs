#### Aktualizacja

Wtyczka jest aktualizowana przez zastąpienie jej katalogu w repozytorium. W nowej gałęzi:

[inline-code-attrs-start title = 'Aktualizacja wtyczki FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Wypchnij gałąź i otwórz pull requesty tak samo jak przy pierwszej instalacji. Wtyczka wykrywa nową wersję przy pierwszym żądaniu WordPressa po wdrożeniu i w razie potrzeby aktualizuje swoje tabele w bazie danych. Połączenie z FastComments oraz ustawienia wtyczki są zachowywane.

Panel `Plugins` w VIP Dashboard wyświetla dostępne aktualizacje dla wdrożonych wtyczek ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Usuwanie

Dezaktywacja wtyczki usuwa token połączenia z bazy danych WordPressa i usuwa zaplanowane zdarzenie synchronizacji. Ten kod uruchamia się tylko wtedy, gdy wtyczka jest dezaktywowana na ekranie `Plugins`. Usunięcie linii z `plugin-loader.php` nie uruchamia go, a token i zaplanowane zdarzenie pozostają w bazie danych.

Aby usunąć wtyczkę, która została aktywowana w kodzie:

1. Usuń linię `wpcom_vip_load_plugin()` z `/client-mu-plugins/plugin-loader.php` i wdróż. Zachowaj katalog `plugins/fastcomments`.
2. Na ekranie `Plugins` kliknij `Activate` pod FastComments, jeśli wtyczka jest nieaktywna, a następnie kliknij `Deactivate`.
3. Usuń katalog `plugins/fastcomments` z repozytorium i wdróż.

Komentarze, które zostały zsynchronizowane z WordPressem, pozostają w bazie danych WordPressa, a sekcja komentarzy motywu jest ponownie wyświetlana. Komentarze na Twoim koncie FastComments nie są usuwane. Aby najpierw skopiować najnowsze komentarze do WordPressa, uruchom `Manually Sync` przed usunięciem wtyczki.