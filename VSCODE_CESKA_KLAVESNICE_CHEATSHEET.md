# VS Code Cheatsheet - Česká Klávesnice (WSL Debian)

## Základní Informace

**Prostředí:** WSL Debian + VS Code spuštěné z terminálu (`code .`)
**Klávesnice:** Česká QWERTY (na notebooku)
**Poznámka:** Na české klávesnici jsou závorky a speciální znaky na jiných pozicích!

### Mapování Znaků na České Klávesnici
- `Shift + 9` = `(`
- `Shift + 0` = `)`
- `Shift + [` = `{`
- `Shift + ]` = `}`
- `AltGr + <` = `|` (pipe)
- `Ctrl + Alt + <` = `\` (backslash - alternativa)

---

## 1. Základní Navigace a Editace

### Pohyb v Editoru

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Jít na řádek | `Ctrl + G` | Otevře dialog "Go to Line" |
| Jít na soubor | `Ctrl + P` | Fuzzy search mezi soubory |
| Jít na symbol | `Ctrl + Shift + O` | Funkce, třídy v souboru |
| Jít na symbol v projektu | `Ctrl + T` | Vyhledej libovolný symbol |
| Konec souboru | `Ctrl + End` | Skočí na poslední řádek |
| Začátek souboru | `Ctrl + Home` | Skočí na první řádek |
| Jít na pozici | `Ctrl + K, Ctrl + G` | Otevře "Go to Line" dialog |

### Výběr a Kopírování

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Vybrat slovo | `Ctrl + D` | Vybere aktuální slovo |
| Vybrat další slovo | `Ctrl + D` (znovu) | Přidá další výskyt slova |
| Vybrat všechny výskyty | `Ctrl + Shift + L` | Všechny výskyty v souboru |
| Vybrat řádek | `Ctrl + L` | Vybere celý řádek |
| Rozšířit výběr | `Shift + ↑/↓` | Rozšíří výběr nahoru/dolů |
| Sbalení výběru | `Escape` | Odebere všechny kurzory |
| Zkopíruj řádek | `Ctrl + C` | Bez vybrání - zkopíruje celý řádek |
| Vyřízni řádek | `Ctrl + X` | Bez vybrání - vyřízne celý řádek |

---

## 2. Vyhledávání a Nahrazování

### Vyhledávání

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Najdi | `Ctrl + F` | Otevře search panel |
| Najdi a nahraď | `Ctrl + H` | Search + Replace panel |
| Najdi v souborech | `Ctrl + Shift + F` | Hledá ve všech souborech |
| Další výskyt | `Enter` nebo `F3` | Skočí na další nalezenou položku |
| Předchozí výskyt | `Shift + Enter` nebo `Shift + F3` | Skočí na předchozí položku |
| Uzavři search | `Escape` | Zavře search panel |
| Nahraď aktuální | `Ctrl + Shift + 1` | Nahradí aktuální výskyt |
| Nahraď všechny | `Ctrl + Alt + Enter` | Nahradí všechny výskyty |

### Regex Search (V Search Poli)

Klikni na `.*` ikonku v search poli pro regex mode.

```
\d+          # Jakékoli číslo
\w+          # Slovo (písmena, čísla, _)
^            # Začátek řádku
$            # Konec řádku
[a-z]        # Znaky od a do z
(abc)        # Grupa
```

---

## 3. Editace Kódu

### Základní Operace

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Kommentuj řádek | `Ctrl + /` | Přidá/odebere `//` nebo `/* */` |
| Přesuň řádek nahoru | `Alt + ↑` | Přesune řádek o jeden nahoru |
| Přesuň řádek dolů | `Alt + ↓` | Přesune řádek o jeden dolů |
| Duplikuj řádek | `Ctrl + Shift + D` | Zkopíruje řádek pod něj |
| Smaž řádek | `Ctrl + Shift + K` | Smaže celý řádek |
| Vlož řádek výše | `Ctrl + Shift + Enter` | Vloží nový řádek výše |
| Vlož řádek níže | `Ctrl + Enter` | Vloží nový řádek níže |
| Změň casing | `Ctrl + K, Ctrl + U` | Na VELKÁ |
| Změň casing dolní | `Ctrl + K, Ctrl + L` | Na malá |

### Zarovnání a Formátování

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Formátuj dokument | `Shift + Alt + F` | Spustí formatter (Prettier, atd.) |
| Formátuj výběr | `Ctrl + K, Ctrl + F` | Formátuj jen vybranou část |
| Auto-indent | `Ctrl + Shift + I` | Automatické odsazení |
| Zvětši odsazení | `Tab` | O jeden level vpravo |
| Zmenši odsazení | `Shift + Tab` | O jeden level vlevo |

---

## 4. IntelliSense a Autocomplete

### Automatické Doplnění

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Spusť IntelliSense | `Ctrl + Space` | Otevře autocomplete menu |
| Přijmi návrh | `Tab` nebo `Enter` | Přijme vybraný návrh |
| Zruš autocomplete | `Escape` | Zavře autocomplete |
| Další návrh | `↓` | Dolů v listu návrhů |
| Předchozí návrh | `↑` | Nahoru v listu návrhů |
| Záznam parametrů | `Ctrl + Shift + Space` | Zobrazí parametry funkce |

---

## 5. Refaktoring a Akce Kódu

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Akce kódu | `Ctrl + .` | Kontextové nabídky (rename, extract, atd.) |
| Quick fix | `Ctrl + .` | Oprav chyby, import, atd. |
| Rename symbol | `F2` | Přejmenuj proměnnou všude |
| Go to definition | `F12` nebo `Ctrl + Click` | Jdi na definici |
| Peek definition | `Alt + F12` | Náhled definice bez otevření |
| Go to references | `Shift + F12` | Zobraz všechny reference |
| Jdi zpět | `Alt + ←` | Zpátky na předchozí pozici |
| Jdi vpřed | `Alt + →` | Vpřed na další pozici |

---

## 6. Terminál a Debugging

### Terminál

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Otevři/zavři terminál | `Ctrl + `` | Backtick (pod Escape na CZ klávesnici) |
| Nový terminál | `Ctrl + Shift + `` | Otevře nový tab terminálu |
| Zaměř se na terminál | `Ctrl + J` | Zvětší terminál |
| Zaměř se na editor | `Ctrl + J` (znovu) | Zmenší terminál |
| Vymaž terminál | `Ctrl + Shift + X` | Zavře terminál |

### Debugging

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Spusť debug | `F5` | Spustí debug session |
| Pause | `F6` | Pausnul debug |
| Continue | `F5` (v debug módu) | Pokračuj v debugu |
| Step over | `F10` | Jdi na další řádek |
| Step into | `F11` | Vstup do funkce |
| Step out | `Shift + F11` | Vystup z funkce |
| Breakpoint | `F9` | Přidej/odeber breakpoint |

---

## 7. Soubory a Složky

### Explorer (Sidebar)

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Otevři Explorer | `Ctrl + B` | Toggles sidebar |
| Nový soubor | `Ctrl + N` | V Exploreru - nový soubor |
| Nová složka | V Exploreru - klik na ikonu | Nová složka |
| Přejmenuj | `F2` | V Exploreru - přejmenuj |
| Smaž | `Delete` | V Exploreru - smaž soubor |

### Otevřené Soubory

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Přepni na další tab | `Ctrl + Tab` | Následující otevřený soubor |
| Přepni na předchozí | `Ctrl + Shift + Tab` | Předchozí otevřený soubor |
| Přepni na N-tý tab | `Ctrl + 1-8` | Přepnout na konkrétní tab |
| Přepni na poslední tab | `Ctrl + 9` | Poslední otevřený soubor |
| Zavři tab | `Ctrl + W` | Zavře aktuální tab |
| Zavři všechny | `Ctrl + K, Ctrl + W` | Zavře všechny taxy |
| Reload soubor | `Ctrl + R` | Znovu načti soubor |

---

## 8. Panely a Widgety

### Панель (Sidebar)

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Explorer | `Ctrl + B` | Soubory a složky |
| Search | `Ctrl + Shift + F` | Vyhledávání |
| Source Control | `Ctrl + Shift + G` | Git panel |
| Debug | `Ctrl + Shift + D` | Debug panel |
| Extensions | `Ctrl + Shift + X` | Rozšíření |

### Příkazová Paleta

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Příkazová paleta | `Ctrl + Shift + P` | Vyhledej příkazy |
| Quick Open | `Ctrl + P` | Vyhledej soubory |

---

## 9. Rozdělení Editoru (Split)

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Rozděl vlevo/vpravo | `Ctrl + \` | Vertikální split |
| Rozděl výš/níž | `Ctrl + K, Ctrl + \` | Horizontální split |
| Focus další group | `Ctrl + K, Ctrl + →` | Vlevo na pravý split |
| Focus předchozí group | `Ctrl + K, Ctrl + ←` | Vpravo na levý split |
| Zavři split | `Ctrl + K, Ctrl + W` | Zavře aktuální split |

---

## 10. Git (Source Control)

### Git Operace

| Akce | Zkratka | Poznámka |
|------|---------|----------|
| Otevři Source Control | `Ctrl + Shift + G` | Git panel |
| Commit | V Git panelu - ikona ✓ | Commit všech změní |
| Push | V Git panelu - ... menu | Push změn |
| Pull | V Git panelu - ... menu | Pull změn |
| Diff | Klik na soubor v Source Control | Porovnání změn |

### Command Palette Git Příkazy

Stisni `Ctrl + Shift + P` a napiš:
- `git commit` - Commit
- `git push` - Push
- `git pull` - Pull
- `git branch` - Vytvoř/přepni branch
- `git checkout` - Přepni branch

---

## 11. Rozšíření a Nastavení

### Oblíbené Rozšíření (Extensions) pro Web Dev

```
Prettier - Code formatter           # Automatické formátování
ESLint                             # Linting pro JavaScript
ES7+ React/Redux/React-Native      # Snippety pro React
Git Graph                          # Vizualizace Git
Thunder Client                     # API testing (místo Postmanu)
Peacock                            # Barvení workspace
Better Comments                    # Vylepšení komentářů
```

### Instalace Rozšíření

```bash
# Z terminálu v VS Code
code --install-extension esbenp.prettier-vscode
code --install-extension dbaeumer.vscode-eslint
code --install-extension dsznajder.es7-react-js-snippets
```

### Nastavení (settings.json)

Otevři: `Ctrl + ,` (Settings) nebo přímý přístup: `Ctrl + Shift + P` → `Preferences: Open Settings (JSON)`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.wordWrap": "on",
  "files.autoSave": "onFocusChange",
  "editor.minimap.enabled": false,
  "editor.fontSize": 13,
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

---

## 12. WSL Specifické Tipy

### Spuštění VS Code z WSL

```bash
# V terminálu WSL Debian
code .                    # Otevři aktuální složku v VS Code
code file.txt             # Otevři konkrétní soubor
code folder/              # Otevři složku
```

### Konfigurace WSL v VS Code

Při prvním otevření z WSL by se měl VS Code automaticky konfigurovat.
Pokud ne, nainstaluj extenzi: **Remote - WSL** (Microsoft)

```
Ctrl + Shift + X → vyhledej "Remote - WSL" → Install
```

### Terminal v VS Code je WSL Terminal

Když otevřeš terminál (`Ctrl + `` `), měl by být automaticky WSL terminal.

Ověř v nastavení:
```json
{
  "terminal.integrated.defaultProfile.linux": "bash"
}
```

---

## 13. Keyboard Shortcuts Pro Českou Klávesnici - Speciální Poznámky

### Problematické Znaky na České Klávesnici

| Znak | Jak se Zadává | Poznámka |
|------|---------------|----------|
| `{` | `Shift + [` | Levá složená závorka |
| `}` | `Shift + ]` | Pravá složená závorka |
| `[` | `Alt + [` nebo `Ctrl + Alt + [` | Levá hranatá závorka |
| `]` | `Alt + ]` nebo `Ctrl + Alt + ]` | Pravá hranatá závorka |
| `\` | `Ctrl + Alt + <` | Backslash |
| `\|` | `AltGr + <` nebo `Ctrl + Alt + <` | Pipe - tricky! |
| `~` | `Ctrl + Alt + +` | Vlnka |
| `` ` `` | Pod Escape (bez modifikátoru) | Backtick pro terminál |
| `#` | `Ctrl + Alt + X` | Haš |

### Tipy pro Používání v Kódu

Pokud máš problém se speciálními znaky:
1. Přepni si klávesnici dočasně na US layout (`Ctrl + Space` v Linuxu)
2. Nebo si nastav custom keybindings v VS Code
3. Nebo používej Visual Studio Code na angličtinu nastavit `keyboard.layout` v settings

---

## 14. Custom Keybindings (Pokud Chceš Upravit)

Otevři: `Ctrl + K, Ctrl + S` (Keyboard Shortcuts)

Nebo přímý přístup k `keybindings.json`:
```
Ctrl + Shift + P → Preferences: Open Keyboard Shortcuts (JSON)
```

Příklad custom bindingu:
```json
[
  {
    "key": "ctrl+alt+c",
    "command": "editor.action.commentLine",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+shift+f",
    "command": "editor.action.formatDocument",
    "when": "editorTextFocus"
  }
]
```

---

## 15. Tipů a Triků

### Rychlá Selekcí Kódu

```
Ctrl + L            # Vybere celý řádek
Ctrl + D            # Vybere slovo
Ctrl + Shift + L    # Všechny výskyty slova
Ctrl + A            # Vybere všechno
```

### Jumping Around

```
Ctrl + G            # Go to line
Ctrl + P            # Go to file
F12                 # Go to definition
Shift + F12         # Go to references
Alt + ←/→           # Historii navigace
```

### Snippety

Pokud máš nainstalovaná rozšíření (např. ES7+ React):
```
Napiš zkratku (např. "rcc" pro React class component)
Stisni Tab nebo Enter
Snippet se rozbalí
```

### Zen Mode (Úplně bez Distrakcí)

```
Ctrl + K, Z         # Toggle Zen Mode
Escape              # Ukončit Zen Mode
```

---

## 16. Řešení Běžných Problémů

### Problém: Některé Zkratky Nefungují

**Řešení:**
1. Zkontroluj v `Ctrl + K, Ctrl + S` (Keyboard Shortcuts) jestli zkratka není přiřazena něčemu jinému
2. Přepíši v `keybindings.json` s vlastní vazbou
3. Zkontroluj, jestli VS Code má focus (není v terminálu)

### Problém: Backslash nebo Pipes Nefungují

Na české klávesnici jsou tyto znaky tricky. Zkus:
1. `AltGr + <` pro pipe `|`
2. `Ctrl + Alt + <` pro backslash `\`
3. Případně si nastav auto-correct v Prettier

### Problém: Terminal se Neotevírá

```bash
# V terminálu WSL zkontroluj
which code
# Mělo by vrátit cestu

# Pokud ne, nainstaluj remote extension
code --install-extension ms-vscode-remote.remote-wsl
```

---

## 17. Nejčastěji Používané Zkratky (Top 10)

1. **`Ctrl + P`** - Otevři soubor (nejčastěji používáno!)
2. **`Ctrl + /`** - Zakomentuj řádek
3. **`Ctrl + H`** - Find & Replace
4. **`F2`** - Rename symbol
5. **`Ctrl + .`** - Quick fix / Akce kódu
6. **`Ctrl + B`** - Sidebar toggle
7. **`Ctrl + `` `` - Terminál
8. **`Ctrl + Shift + P`** - Příkazová paleta
9. **`Alt + ↑/↓`** - Přesuň řádek
10. **`Ctrl + D`** - Vyberi slovo / Vícenásobné kurzory

---

## Cheat Sheet jako Reference

Vytiskni si tuto sekci:

```
NAVIGACE:           EDITACE:            VYHLEDÁVÁNÍ:
Ctrl + P = Soubor   Ctrl + / = Comment  Ctrl + F = Find
Ctrl + G = Řádek    Ctrl + X = Cut      Ctrl + H = Replace
F12 = Definition    Ctrl + D = Copy     Ctrl + T = Symbol
Alt + ← = Back      Alt + ↑/↓ = Move    Shift + F12 = Ref

TERMINÁL:           OSTATNÍ:
Ctrl + `` = Toggle  Ctrl + . = Fix
Ctrl + J = Focus    Ctrl + K,W = Close
                    Ctrl + B = Sidebar
```

---

*Poslední aktualizace: VS Code 1.95+, WSL Debian, Česká Klávesnice*

**Poznámka:** Pokud máš problémy se speciálními znaky, je to normální na české klávesnici. Inspiruj se touto mapovací tabulkou a případně si vytvoř custom keybindings!
