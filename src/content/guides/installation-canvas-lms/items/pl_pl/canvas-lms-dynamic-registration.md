FastComments obsługuje również rejestrację dynamiczną LTI 1.3 w Canvas. Zamiast ręcznie tworzyć klucz dewelopera i kopiować identyfikator klienta, Canvas rejestruje FastComments za Ciebie, a kod rejestracyjny łączy go z Twoim kontem FastComments.

#### Uzyskaj kod rejestracyjny

1. Przejdź do <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">strony konfiguracji LTI 1.3 w FastComments</a>.
2. Pozostaw **Platform** jako **Auto-detect** i kliknij **Generate URL**.
3. Zachowaj wyświetlony adres URL. Kod to jego ostatnia część. Wygasa 30 minut po wygenerowaniu i działa jednorazowo.

#### Zarejestruj FastComments w Canvas

1. Zaloguj się do Canvas jako administrator i przejdź do **Admin** > Twoje konto > **Apps** > **Manage**.
2. Kliknij **Install a New App**, wybierz **Dynamic Registration** i wprowadź ten **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas otworzy ekran FastComments z prośbą o kod rejestracyjny. Wklej adres URL z poprzedniego kroku (lub tylko kod na jego końcu) i kliknij **Connect**.
4. Przejrzyj aplikację w Canvas i dokończ instalację. FastComments żąda umiejscowień **Assignment View** i **Rich Content Editor** oraz poziomu prywatności **Public**, dzięki czemu imiona, adresy e-mail i awatary są używane do logowania studentów i instruktorów.

Nowa konfiguracja pojawi się na <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">Twojej stronie Canvas LTI w FastComments</a>, a uruchomienia działają tak samo jak w przypadku konfiguracji utworzonej za pomocą klucza dewelopera. Kontynuuj z [Add to a Course](#canvas-lms-add-to-course).

Jeśli ekran z kodem informuje, że kod nie został znaleziony, oznacza to, że wygasł lub został już użyty. Wygeneruj nowy adres URL i spróbuj ponownie.