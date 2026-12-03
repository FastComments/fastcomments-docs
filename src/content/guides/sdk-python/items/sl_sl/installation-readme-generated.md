### Namestitev iz GitHub

Namestite neposredno iz oznake izdaje (priporočeno, popolnoma reproducibilno):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Uporabite oznako namesto veje, da so gradnje deterministične. Isti format deluje tudi v `requirements.txt`:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

Vsaka označena [izdaja na GitHub](https://github.com/FastComments/fastcomments-python/releases) ima priloženo tudi zgrajeno datoteko wheel, če raje namestite binarni artefakt neposredno.

### Vsebina knjižnice

Ta knjižnica vsebuje dva modula: generiranega odjemalca API in osnovno Python knjižnico, ki vsebuje ročno napisane pripomočke za lažje delo z API, vključno s podporo za SSO.

- [Dokumentacija odjemalca API](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [Dokumentacija osnovne knjižnice, vključno s primeri SSO](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### Javni v primerjavi z zavarovanimi API

Za odjemalca API obstajajo trije razredi: `DefaultApi`, `PublicApi` in `ModerationApi`. `DefaultApi` vsebuje metode, ki zahtevajo vaš API ključ, `PublicApi` pa vsebuje metode, ki jih je mogoče klicati neposredno iz brskalnika/mobilne naprave itd. brez overjanja. `ModerationApi` ponuja obsežen nabor živih in hitrih API-jev za moderiranje. Vsaka metoda `ModerationApi` sprejema parameter `sso` in se lahko overi prek SSO ali piškotka seje FastComments.com.