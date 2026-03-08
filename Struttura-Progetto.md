# Struttura del Progetto

## Stack tecnologico

| Componente | Tecnologia |
|------------|------------|
| Framework | Flutter 3.x |
| Linguaggio | Dart |
| DB locale | SQLite (sqflite) |
| DB cloud | Supabase (PostgreSQL) |
| Auth | Supabase Auth |
| API libri | Google Books + Open Library (fallback) |
| Installer | InnoSetup 6 |
| Web deploy | GitHub Pages |

---

## Struttura directory

```
BookReview/
├── src/                          # Progetto Flutter
│   ├── lib/
│   │   ├── config/               # app_config.dart, supabase_config.dart
│   │   ├── database/             # db_helper.dart (SQLite CRUD)
│   │   ├── models/               # book, review, public_review, wishlist_book
│   │   ├── screens/              # tutte le schermate
│   │   ├── services/             # auth, book_api, settings, supabase
│   │   ├── utils/                # date_format.dart
│   │   ├── widgets/              # star_rating.dart
│   │   └── main.dart
│   └── pubspec.yaml
├── docs/                         # Build web → GitHub Pages
├── installer/                    # Output installer InnoSetup
├── bookshelf_setup.iss           # Script InnoSetup
├── build_apk.bat                 # Script build APK
├── update_supabase.ps1           # Aggiorna app_version su Supabase
└── CHANGELOG.md
```

---

## Build e release

### Windows EXE
```bash
cd src && flutter build windows --release
```

### Installer InnoSetup
```bash
"C:/Program Files (x86)/Inno Setup 6/ISCC.exe" bookshelf_setup.iss
```

### Android APK
```bat
build_apk.bat  # fix JAVA_HOME per JDK 17
```

### Web
```bash
cd src && flutter build web --release
# copiare src/build/web/ in docs/
```

---

## Checklist nuova release

1. Aggiorna `version` in `pubspec.yaml`
2. Aggiorna `_currentVersion` in `about_screen.dart`
3. Aggiorna versione in `bookshelf_setup.iss`
4. Aggiorna `CHANGELOG.md`
5. Build Windows + APK + Web
6. `git commit && git push`
7. `gh release create vX.X.X file.exe file.apk`
8. Esegui `update_supabase.ps1`
9. Aggiorna questa Wiki (versione in `Home.md`)
