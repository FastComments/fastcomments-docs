### Namestitev iz GitHuba

Namestite neposredno iz oznake izdaje (priporočeno, popolnoma reproducibilno):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Uporabite oznako namesto veje, da so gradnje deterministične. Isti zapis deluje v `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

Vsaka označena [izdaja na GitHubu](https://github.com/FastComments/fastcomments-python/releases) ima priloženo tudi zgrajeno datoteko wheel, če raje namestite binarni artefakt neposredno.

### Vsebina knjižnice

Ta knjižnica vsebuje dva modula: generiranega odjemalca API in osnovno Python knjižnico, ki vsebuje ročno napisane pripomočke za lažje delo z API, vključno s podporo za SSO.

- [Dokumentacija odjemalca API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacija osnovne knjižnice, vključno s primeri SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Javni proti zavarovanim API-jem

Za odjemalca API obstajajo trije razredi: `DefaultApi`, `PublicApi` in `ModerationApi`. `DefaultApi` vsebuje metode, ki zahtevajo vaš API ključ, `PublicApi` pa metode, ki jih je mogoče klicati neposredno iz brskalnika/mobilne naprave/idr. brez overjanja. `ModerationApi` ponuja obsežen nabor hitrih API-jev za moderiranje v živo. Vsaka metoda `ModerationApi` sprejme parameter `sso` in se lahko overi prek SSO ali piškotke seje FastComments.com.