# Stylemate — utgivelser

Byggefiler for Stylemate-appen. Kildekoden ligger i et privat repo.

### Last ned appen

**[Stylemate.apk](https://github.com/ai2025no/stylemate-releases/raw/main/Stylemate.apk)**

Åpne lenken i nettleseren på telefonen, åpne filen og godta «Installer fra
ukjent kilde». Du trenger bare gjøre dette én gang — appen oppdaterer seg selv
etterpå.

### Hva ligger her

| Fil | Hva det er |
|---|---|
| `Stylemate.apk` | Selve appen, med oppdateringsmotoren innebygd |
| `version.json` | Hvilken versjon appen skal hente |
| `bundle-*.zip` | Web-laget appen laster inn ved oppdatering |

Repoet må være **offentlig**, ellers når ikke appen fram til filene.

### Slik publiseres en oppdatering

Fra kildekode-repoet:

```bash
npm run ota 1.0.3 "Hva som er nytt"
npm run publish-ota
```
