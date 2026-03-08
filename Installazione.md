# Installazione

## Windows

### Requisiti
- Windows 10 o Windows 11 (64-bit)
- Nessuna dipendenza esterna necessaria

### Procedura
1. Vai alla [pagina delle release](https://github.com/ClaudioBecchis/volidicarta/releases/latest)
2. Scarica il file `VoliDiCarta_vX.X.X_Setup.exe`
3. Esegui il file scaricato e segui il wizard (Avanti → Installa → Fine)
4. L'app sarà disponibile nel menu Start come **Voli di Carta**

> **Nota sicurezza:** Windows potrebbe mostrare "Windows ha protetto il PC". Clicca "Ulteriori informazioni" → "Esegui comunque". Il codice sorgente è pubblico su GitHub.

### Verifica integrità SHA-256 (opzionale)
```powershell
(Get-FileHash "VoliDiCarta_vX.X.X_Setup.exe" -Algorithm SHA256).Hash
```
Confronta con il valore pubblicato nelle note della release.

### Disinstallazione
Pannello di Controllo → Programmi → Voli di Carta → Disinstalla

---

## Android

### Requisiti
- Android 6.0 (Marshmallow) o superiore

### Procedura
1. Su **Impostazioni → Sicurezza**, abilita **"Origini sconosciute"** (o "Installa app sconosciute" su Android 8+)
2. Vai alla [pagina delle release](https://github.com/ClaudioBecchis/volidicarta/releases/latest) dal browser del telefono
3. Scarica `VoliDiCarta_vX.X.X.apk`
4. Apri il file APK e conferma l'installazione

---

## Web (senza installazione)

Usa l'app direttamente dal browser: **https://claudiobecchis.github.io/volidicarta/**

> I dati web vengono salvati nel browser (WebAssembly/IndexedDB) e non sono sincronizzati tra dispositivi.

---

## Aggiornamenti automatici (solo Windows)

L'app include un sistema di aggiornamento in-app. Vedi [[Aggiornamenti-Automatici]].
