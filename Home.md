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

**v1.3.3** — [Changelog completo](https://github.com/ClaudioBecchis/volidicarta/blob/master/CHANGELOG.md)

### Novità v1.3.3
- Guard Supabase nel service layer — elimina StateError su tutti gli screen (BUG-NEW-A 🔴)
- Profile network_security_config esplicito (BUG-NEW-D)

### Novità v1.3.2
- Fix crash salvataggio Windows: db usa getApplicationSupportDirectory() (BUG-DB 🔴)
- i18n: 10 stringhe hardcoded localizzate in 10 lingue (BUG-I18N 🟢)
- Community screen protetta con try/catch (BUG-Y 🟢)

### Novità v1.3.1
- Fix crash avvio Android: `LoginScreen` accedeva a `Supabase.instance` prima dell'inizializzazione (BUG-V 🔴)
- Fix rimozione dalla wishlist senza try/catch (BUG-W 🟡)
- `main()` e `SplashScreen` protetti con try/catch e guard Supabase

### Novità v1.3.0
- Fix crash APK critico in schermata Cerca (BUG-J 🔴)
- Fix crash e spinner bloccato in Wishlist, Le mie recensioni, Dettaglio libro (BUG-K/L/M 🟡)
- Sessione scaduta in WriteReview mostra messaggio anziché crashare (BUG-N 🟡)
- Validazione date lettura: la data di fine non può precedere l'inizio (BUG-R 🟢)
- StatsScreen completamente localizzata (BUG-S 🟢) e WishlistScreen usa chiave i18n (BUG-T 🟢)
- Versione in "Info App" letta dinamicamente da `package_info_plus` (BUG-U 🟢)

### Novità v1.2.0
- Filtro lingua con ChoiceChip 🇮🇹 ITA / 🇬🇧 ENG / 🌐 Tutti nella ricerca
- Condivisione nativa del libro via foglio di sistema (`share_plus`)
- i18n completa in 10 lingue; dark mode profonda nelle card

---

*Sviluppato da [Claudio Becchis](https://polariscore.it) · Flutter · SQLite · Supabase*
