# Základní terminálové příkazy – praktický tahák

Stručný přehled příkazů ve formátu **console block + význam**.

---

## Navigace & základy

```console
cd -
```

Jdi do předchozího adresáře

```console
pushd dir/dir
```

Přesun do adresáře a uložení do stacku

```console
popd
```

Návrat na předchozí adresář ze stacku

```console
dirs
```

Zobrazí stack adresářů

```console
pwd -P
```

Zobrazí fyzickou cestu (bez symlinků)

```console
ls -lah
```

Detailní výpis včetně skrytých souborů

```console
source ~/.bashrc
```

Znovu načte konfiguraci shellu

---

## Terminál & výstup

```console
reset
```

Resetuje a vyčistí terminál

---

## Historie & zrychlení práce

```console
history
```

Zobrazí celou historii příkazů

```console
history | grep "ssh"
```

Vyhledá příkazy obsahující `ssh`

```console
!!
```

Spustí poslední příkaz (často `sudo !!`)

```console
Alt + .
```

Vloží poslední argument předchozího příkazu

---

## Vyhledávání souborů

```console
sudo updatedb
```

Aktualizuje databázi pro `locate`

```console
locate prikazy.txt
```

Rychlé vyhledání souboru v systému

---

## Zápis do souboru

```console
echo 'echo "Čau světe!"' > hello.sh
```

Zapíše obsah do souboru

```console
echo 'echo "Čau po druhé světe!"' >> hello.sh
```

Přidá řádek na konec souboru

---

## Klávesové zkratky (Readline)

```console
Ctrl + K
```

Smaže text od kurzoru do konce řádku

```console
Ctrl + U
```

Smaže text od kurzoru k začátku řádku

```console
Ctrl + W
```

Smaže slovo před kurzorem

```console
Ctrl + Y
```

Vloží poslední smazaný text

```console
Ctrl + X Ctrl + E
```

Otevře rozepsaný příkaz v editoru

---

## Síť & identita systému

```console
hostname
```

Zobrazí název (hostname) systému

```console
hostname -I
```

Zobrazí IP adresy aktuálního stroje

```console
ip a
```

Zobrazí síťová rozhraní a IP adresy (moderní náhrada `ifconfig`)

```console
ip route
```

Zobrazí routing tabulku

```console
whoami
```

Zobrazí aktuálního uživatele

```console
id
```

Zobrazí UID, GID a skupiny uživatele

```console
uname -a
```

Informace o jádru a systému

```console
ssh -i ~/.klice/exlibri.pem admin@3.125.160.215
```

Přihlášení na vzdálený server pomocí SSH klíče

---

## Služby & server

```console
sudo systemctl restart apache2
```

Restart Apache (systemd)

```console
sudo systemctl stop postgresql
```

Zastaví PostgreSQL

```console
sudo service mariadb stop
```

Zastaví MariaDB

```console
sudo service apache2 stop
```

Zastaví Apache (service)

```console
sudo /etc/init.d/apache2 stop
```

Zastaví Apache (init.d)

```console
sudo service php8.1-fpm restart
```

Restart PHP-FPM

```console
sudo /etc/init.d/apache2 start
```

Spuštění Apache pomocí init skriptu

---

## Oprávnění & vlastnictví (filesystem)

```console
chmod +x hello.sh
```

Přidá spustitelné právo (execute) souboru

```console
chmod 644 file.txt
```

Nastaví práva: vlastník RW, ostatní jen čtení

```console
chmod 755 script.sh
```

Běžné nastavení pro skripty a binárky

```console
chmod -R 755 dir/
```

Rekurzivní změna oprávnění adresáře

```console
chown user:group file.txt
```

Změní vlastníka a skupinu souboru

```console
chown -R www-data:www-data /var/www
```

Typické nastavení práv pro webový server

```console
ls -l
```

Zobrazí oprávnění, vlastníka a skupinu

---

## Bash skripty

```console
sh hello.sh
```

Spuštění přes `sh`

```console
bash hello.sh
```

Spuštění přes `bash`

```console
./hello.sh
```

Přímé spuštění (vyžaduje spustitelné právo)

---

## Síťová diagnostika

```console
ping -c 5 example.com
```

Otestuje dostupnost hostu (5 ICMP paketů)

```console
traceroute example.com
```

Zobrazí cestu paketů k cílovému serveru

```console
mtr -t google.cz
```

Základní síťová diagnostika (ping + traceroute)

```console
mtr -4b -t google.cz
```

IPv4 + zobrazení ztrát paketů

```console
ss -tlnp
```

Zobrazí otevřené porty a naslouchající služby

```console
netstat -tlnp
```

Starší alternativa k `ss` (porty a procesy)

```console
dig example.com
```

DNS dotaz (A, MX, NS, TXT…)

```console
curl -I https://example.com
```

HTTP HEAD request – pouze hlavičky

```console
curl -v https://example.com
```

Detailní (verbose) HTTP požadavek

---

## Počítání řádků, slov a znaků

```console
wc -l < hello.sh
```

Počet řádků v souboru

```console
cat hello.sh | wc -l
```

Totéž pomocí pipe

```console
wc -l
```

Počet řádků

```console
wc -w
```

Počet slov

```console
wc -c
```

Počet bytů

```console
wc -m
```

Počet znaků

---

## Proměnné & aritmetika

```console
a=$(cat hello.sh | wc -l)
```

Uložení výstupu příkazu do proměnné

```console
echo $(($a + 2))
```

Aritmetická operace s proměnnou

---

## Alias

```console
alias firefox=/var/lib/flatpak/exports/bin/org.mozilla.firefox
```

Zkrácení dlouhé cesty k binárce

---

*Cheat‑sheet ve stylu dokumentace: příkaz → význam.*
