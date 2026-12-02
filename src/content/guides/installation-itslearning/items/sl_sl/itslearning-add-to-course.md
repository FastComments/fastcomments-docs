Aplikacije itslearning razširjajo meni **Add** (Dodaj) tečaja, viri, ustvarjeni z aplikacijo, pa lahko dodate v načrt (plan).

#### Dodajanje FastComments v načrt

1. Odprite tečaj in kliknite naslov načrta. Če načrt ni na naslovnici tečaja, ga poiščite pod zavihkom **Plans** (Načrti).
2. V razdelku **Resources and activities** (Viri in dejavnosti) kliknite **Add** (Dodaj).
3. Kliknite **Show all** (Pokaži vse), da prikažete vse vrste virov, ki so vam na voljo.
4. Izberite **FastComments**.
5. V nastavitvi **Visibility** (Vidnost) načrta in v nastavitvah vira vklopite **Visible for students** (Vidno za študente).

Viri, dodani z zavihka **Resources** (Viri) tečaja namesto iz načrta, niso dodani v načrt.

#### Identiteta niti

Vsak vir FastComments ima svojo nit komentarjev, ki je vezana na ID povezave LTI vira.
#### Omejitev javnega dostopa (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsakdo, ki ugane URL niti ali API končno točko, si lahko ogleda komentarje, tudi zunaj itslearning. Za razprave v tečaju omejite ogled na uporabnike, ki zaženejo FastComments iz itslearning.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditve pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments** (Zahtevaj SSO za ogled komentarjev), nato pa nastavite varnostno raven na **Secure SSO** (Varen SSO), tako da se niti lahko naložijo samo prek podpisanega zagona LTI.

Za celoten postopek, vključno z omejitvijo pravila na eno domeno ali stran, glejte [Zaščita niti komentarjev z enotno prijavo (SSO)](/guide-customizations-and-configuration.html#sso-require-to-view-comments).