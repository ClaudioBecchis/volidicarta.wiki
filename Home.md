# Voli di Carta — Wiki

**Voli di Carta** è un'app per recensire e catalogare i libri che hai letto, con supporto per community, statistiche e aggiornamenti automatici.

---

## Piattaforme

| Piattaforma | Formato | Link |
|-------------|---------|------|
| Windows 10/11 | Installer EXE | [Ultima release](https://github.com/ClaudioBecchis/volidicarta/releases/latest) |
| Android 6+ | APK | [Ultima release](https://github.com/ClaudioBecchis/volidicarta/releases/latest) |
| Web | Browser | [Apri l'app](https://claudiobecchis.github.io/volidicarta/) |

---

## Documentazione

| Pagina | Descrizione |
|--------|-------------|
| [[Installazione]] | Come installare su Windows e Android |
| [[Guida-Uso]] | Come usare l'app — ricerca, recensioni, statistiche |
| [[Community]] | Community online, like, condivisione recensioni |
| [[Aggiornamenti-Automatici]] | Come funziona il sistema di aggiornamento in-app |
| [[FAQ]] | Domande frequenti |
| [[Struttura-Progetto]] | Architettura per sviluppatori |

---

## Versione attuale

**v1.2.0** — [Changelog completo](https://github.com/ClaudioBecchis/volidicarta/blob/master/CHANGELOG.md)

---

*Sviluppato da [Claudio Becchis](https://polariscore.it) · Flutter · SQLite · Supabase*

### Novità v1.2.0
- Filtro lingua con chip 🇮🇹/🇬🇧/🌐 nella ricerca (sostituisce il vecchio toggle)
- Condivisione nativa del libro tramite foglio di condivisione del sistema (share_plus)
- i18n completa: tutte le stringhe UI tradotte in 10 lingue
- Dark mode profonda: colori decorativi nelle card ora dark-aware
- Test automatici reali con sqflite_ffi (db + semver)
- Fix crash APK su Android: try/catch in Dashboard e Statistiche (BUG-H, BUG-I)
- Fix UAC timing su Windows (BUG-G)
