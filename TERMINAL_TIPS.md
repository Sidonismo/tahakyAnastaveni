# 50 Nejlepších Terminálu Tipů a Tricků

## Navigace a Základy
1. **cd -** - Jdi na předchozí adresář
2. **pushd/popd** - Ulož a vrať se z adresáře (lepší než cd -)
3. **dirs** - Zobraz stack adresářů
4. **pwd -P** - Zobraz fyzickou cestu (ne symlink)
5. **ls -lah** - Detailní seznam se skrytými soubory

## Práce s Procesy
6. **ps aux | grep název** - Najdi proces
7. **top -o %CPU** - Procesy seřazené podle CPU
8. **kill -9 PID** - Zabij proces (force)
9. **bg/fg** - Vůdce na pozadí/popředí
10. **jobs** - Seznam backgroundních jobů
11. **nohup příkaz &** - Spusť bez hangup-u
12. **watch 'příkaz'** - Opakuj příkaz každou sekundu

## Soubory a Adresáře
13. **find . -name "*.js" -type f** - Najdi soubory
14. **find . -newer файл** - Najdi novější soubory
15. **stat soubor** - Detailní informace o souboru
16. **file soubor** - Určí typ souboru
17. **du -sh .** - Velikost adresáře
18. **ls -lhS** - Seřaď soubory podle velikosti
19. **tree -L 2** - Stromový seznam (2 úrovně)

## Text Processing
20. **grep -r "text" .** - Rekurzivně hledej text
21. **sed 's/old/new/g' file** - Zamění text v souboru
22. **awk '{print $2}' file** - Vytiskni druhý sloupec
23. **cut -d: -f1 file** - Vyjmi první pole (oddělovač :)
24. **wc -l file** - Počet řádků
25. **tail -f logfile** - Sleduj log v reálném čase
26. **head -20 file** - Prvních 20 řádků
27. **sort -u** - Setřiď a odstraň duplikáty

## Síť a HTTP
28. **curl -v https://example.com** - Verbose HTTP request
29. **curl -H "Header: value" URL** - Přidej header
30. **netstat -tlnp** - Porty a procesy
31. **ss -tlnp** - Moderní náhrada netstat
32. **ping -c 5 example.com** - 5x ping
33. **traceroute example.com** - Cesta k serveru
34. **dig example.com** - DNS lookup
35. **curl -I URL** - Pouze headers (HEAD request)

## Git
36. **git log --oneline -10** - Posledních 10 commitů
37. **git diff --stat** - Souhrn změn
38. **git stash** - Ulož změny dočasně
39. **git reflog** - Vrať se k jakémukoli commitu
40. **git blame file** - Kdo napsal každý řádek

## Výkaz a Produkce
41. **time příkaz** - Změř dobu běhu
42. **time -v příkaz** - Detailní timing (včetně paměti)
43. **timeout 30s příkaz** - Spusť s timeout-em
44. **yes "text"** - Nekonečně opakuj text
45. **yes | rm -ri dir/** - Potvrzuj bez dotazů

## Zajímavé Triky
46. **!$** - Poslední argument předchozího příkazu
47. **!!** - Poslední příkaz (perfect: sudo !!)
48. **Ctrl+R** - Reverse history search
49. **fc** - Edit poslední příkaz v editoru
50. **history | tail -10** - Posledních 10 příkazů

---

## Bonus Tipy

### Alias Příklady
```bash
alias ll='ls -lah'
alias grep='grep --color=auto'
alias gs='git status'
alias ga='git add'
alias gc='git commit'
```

### Užitečné One-Liners
```bash
# Backup všech souborů v zip
find . -type f | zip archive.zip -@

# Najdi velké soubory
find . -type f -size +100M

# Vymažuj temp soubory starší než 7 dní
find /tmp -type f -mtime +7 -delete

# Počet souborů v adresáři
find . -type f | wc -l

# Zkopíruj strukturu bez obsahu
find . -type d | sed 's|[^/]*/| |g' | sort | uniq
```

### Klávesové Zkratky
- **Ctrl+A** - Začátek řádku
- **Ctrl+E** - Konec řádku
- **Ctrl+K** - Smaž od kurzoru do konce
- **Ctrl+U** - Smaž od začátku do kurzoru
- **Alt+D** - Smaž slovo dopředu
- **Ctrl+W** - Smaž slovo vzad
- **Ctrl+Y** - Vrať poslední smazaný text

---

*Tyto tipy by ti měly ušetřit spoustu času při práci v terminálu!*
