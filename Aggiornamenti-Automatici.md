# Aggiornamenti Automatici

Disponibile su **Windows**. Il sistema scarica, verifica (SHA-256) e installa il nuovo installer automaticamente.

---

## Procedura

1. Menu utente → **Info App** → **"Controlla Aggiornamenti"**
2. Se disponibile una nuova versione → clicca **"Installa Aggiornamento"**
3. L'app scarica l'installer con barra di progresso
4. Verifica SHA-256 automatica (integrità garantita)
5. Dialogo di conferma → **"Installa ora"**
6. L'app chiude il database SQLite, avvia il wizard e si chiude

---

## Aggiornamento manuale

[Pagina delle release](https://github.com/ClaudioBecchis/volidicarta/releases/latest) → scarica EXE (Windows) o APK (Android)

---

## Note tecniche

- Confronto versioni **semver** (1.0.10 > 1.0.9)
- Dati aggiornamento letti dalla tabella `app_version` su Supabase
- Su Web e Android: solo link al download manuale
- Il DB SQLite viene chiuso prima dell'installer (no corruzione dati)
