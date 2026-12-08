Dzięki SSO, czyli logowaniu jednokrotnemu, użytkownicy zalogowani do Twojej witryny Joomla komentują na swoim koncie Joomla. Nie ma osobnych kont do utworzenia ani synchronizacji użytkowników do uruchomienia. Ustawienia znajdują się na karcie **Single Sign-On** wtyczki.

<div class="screenshot white-bg">
    <div class="title">Ustawienia Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Ustawienia Single Sign-On" />
</div>

## Tryby SSO

### None (Brak)

Ustawienie domyślne. Goście komentują jako goście lub z kontem FastComments.

### Secure (Bezpieczny)

Podpisuje tożsamość każdego użytkownika Twoim API Secret za pomocą [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), dzięki czemu FastComments może ją zweryfikować. To jedyny tryb, który uniemożliwia odwiedzającemu publikowanie jako inny użytkownik, i jest to zalecany tryb po ustawieniu API Secret. Dopóki nie zostanie wprowadzony API Secret, Secure działa jak None, więc widżet nigdy nie prosi zalogowanych użytkowników o ponowne zalogowanie.

### Simple (Prosty)

Przekazuje nazwę, e-mail i avatar użytkownika do FastComments bez podpisu. Nie wymaga API Secret.

## Inne ustawienia

| Ustawienie | Opis |
|---|---|
| **Commenter Name** | Pokazuj w komentarzach Joomla **Name** lub **Username**. |
| **Gravatar Avatars** | Używaj Gravatara każdego użytkownika jako jego avatara. Adres URL Gravatara zawiera hash adresu e-mail użytkownika. |

Super Users w Joomla są przekazywani do FastComments jako administratorzy, więc mogą moderować z poziomu widżetu komentarzy. Linki logowania i wylogowania widżetu prowadzą do strony logowania Joomla i zadania wylogowania, a następnie zwracają użytkownika do artykułu.

<sup>(Opcjonalnie)</sup> Dodaj swoich administratorów do [Users & Administrators](https://fastcomments.com/auth/my-account/users), a moderatorów do [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators), aby włączyć dla nich śledzenie statystyk.

## Zmiana danych użytkownika

Zanim dane użytkownika zostaną podpisane, wtyczka wywołuje zdarzenie `onFastCommentsUserData`. Wtyczka może zmienić te dane, na przykład aby dodać `displayLabel` lub ustawić `isModerator` dla grupy użytkowników. Argumenty zdarzenia to `subject` (użytkownik Joomla), `userData` i `mode` (`secure` lub `simple`). [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) zawiera przykładową wtyczkę.

Aby dowiedzieć się, jak ogólnie działa SSO, zobacz [sekcję SSO](/guide-customizations-and-configuration.html#sso) w dokumentacji dostosowywania.