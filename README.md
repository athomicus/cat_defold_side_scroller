
Guide a brave cat through dark caves. Outrun the barrier, survive deadly traps and defeat the final boss! The fewer lives you lose, the better your score.
Controls:
Arrow keys / A, D – move
Space / W / Up arrow – jump
R – restart from the first level
Mobile: use the on-screen buttons




## Uruchomienie lokalne (test w przeglądarce)

 

### 1. Zbuduj grę

W edytorze Defold: **Project → Bundle → HTML5 Application…**, 
**Create Bundle**. Do testów zaznacz **Debug**,
 foldery (`*_symbols`, `build_input`) nie są potrzebne do uruchomienia.

### 2. Uruchom serwer

 
 Terminal

**Linux / macOS**

```bash
cd sciezka do builda
python3 -m http.server 8000
```

**Windows (PowerShell lub cmd)**

```bat
cd sciezka do builda
py -m http.server 8000
```

Jeśli `py` nie działa, użyj `python -m http.server 8000`.

Zatrzymanie serwera: `Ctrl + C`.

### 3. Otwórz grę

W przeglądarce  : http://localhost:8000



---
