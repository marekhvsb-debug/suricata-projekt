# Suricata IPS Lab

Semestrální projekt ZBVK (téma 9, Pokročilá konfigurace Suricata IPS), VŠB-TU Ostrava.

Inline IPS na třech virtuálních strojích (VirtualBox), vlastní pravidla, čtyři typy útoků v režimech IDS (`alert`) a IPS (`drop`) a prohlížení logů v EveBoxu.

## Topologie

```
attacker 10.10.1.10 --[net-a]-- suricata-ips (10.10.1.1 | 10.10.2.1) --[net-b]-- victim 10.10.2.10
```

- Ubuntu Server 24.04, Suricata 7.0.3, EveBox 0.32.0.
- Všechny stroje mají kartu 1 jako NAT (SSH přes přesměrování portů 2222 / 2223 / 2224), karty 2 a 3 jsou vnitřní sítě `net-a` a `net-b`.
- `suricata-ips` směruje provoz (`net.ipv4.ip_forward=1`). TTL 63 v odpovědi na ping z útočníka potvrzuje, že provoz jde přes něj.

## Obsah repozitáře

| Cesta | Co obsahuje |
|---|---|
| `konfigurace/suricata.yaml` | Konfigurace Suricaty. Oproti výchozí se liší jen řádkem `- local.rules` v `rule-files`. |
| `konfigurace/local.rules` | Čtyři vlastní pravidla (viz níže). |
| `konfigurace/nftables-ips.txt` | Přesměrování přeposílaných paketů do fronty NFQUEUE 0. |
| `konfigurace/netplan-*.yaml` | Síťová konfigurace všech tří strojů. |
| `logy/fast-log-vyber.txt` | Výběr z `fast.log`: záznamy `[Drop]` (IPS) i `[**]` (IDS) pro všechna čtyři pravidla. |
| `screenshoty/` | Důkazy z testů a z EveBoxu. |

## Spuštění

Pravidlo `nft` není trvalé, po restartu stroje `suricata-ips` se vytváří znovu:

```bash
sudo nft add table inet ips
sudo nft add chain inet ips forward '{ type filter hook forward priority 0; policy accept; }'
sudo nft add rule inet ips forward queue flags bypass to 0
sudo suricata -c /etc/suricata/suricata.yaml -q 0
```

Příznak `bypass` zajistí, že při neběžící Suricatě provoz dál prochází.

Pravidla ET Open se stahují příkazem `suricata-update`. Soubor `local.rules` patří do `/var/lib/suricata/rules/`. Po změně akce pravidla (`alert` / `drop`) stačí živé načtení bez restartu:

```bash
sudo kill -USR2 $(pidof suricata)
```

Před dalším testem počkej na hlášku `rule reload complete` v `/var/log/suricata/suricata.log`.

## Pravidla

| SID | Co chytá | Princip |
|---|---|---|
| 1000001 | ICMP z útočníka na oběť | všechny ICMP pakety mezi dvěma adresami |
| 1000002 | SYN scan (nmap `-sS`) | čisté SYN, více než 20 za 5 s z jedné adresy |
| 1000003 | Hádání hesel na SSH | nové spojení na port 22, více než 3 za 60 s z jedné adresy |
| 1000004 | SQL injection v URL | HTTP URI obsahuje `union` a `select` |

Akce se u každého pravidla přepínala mezi `alert` (IDS) a `drop` (IPS). Soubor `local.rules` v repozitáři je stav po posledním přepnutí: ICMP pravidlo je `alert`, ostatní tři `drop`.

## Výsledky (měřeno na oběti)

| Útok | IDS (`alert`) | IPS (`drop`) |
|---|---|---|
| SYN scan, `nmap -sS -T4 --top-ports 100` | nalezeny porty 22 a 80, 0,26 s | port 22 nenalezen, 61 filtrovaných portů, 5,42 s |
| SSH, `hydra` 40 hesel | přibližně 30 pokusů za minutu, 45× `Failed password` | přibližně 14 pokusů za minutu, 44× `Failed password` |
| SQLi, `curl` s `union select` | HTTP 200, požadavek v logu Apache | HTTP kód 000, požadavek v logu Apache chybí |
| ICMP, `ping` | odpovědi chodí | 100 % ztráta paketů |

Hydru IPS jen zpomalil. Pravidlo zahazuje pouze počáteční SYN nových spojení nad prahem a do šifrovaného SSH Suricata nevidí.

## EveBox

EveBox čte `eve.json` a zobrazuje události ve webovém rozhraní. Spouští se na stroji `suricata-ips`:

```bash
sudo evebox server -D ~/evebox --datastore sqlite --host 0.0.0.0 --input /var/log/suricata/eve.json
```

Na hostiteli je v VirtualBoxu přesměrovaný port TCP 5636 (127.0.0.1 → 5636 hosta), adresa je `https://127.0.0.1:5636`. Přihlašuje se uživatelem `admin`. Heslo EveBox vygeneruje při prvním spuštění a vypíše do konzole, v repozitáři ho nehledej.

V EveBoxu je u každého alertu pole `alert.action`: `blocked` u zahozeného provozu, `allowed` u provozu, který pravidlo jen zalogovalo.

## Poznámky

- Provoz generovaný přímo na stroji `suricata-ips` do řetězce `forward` nechodí, útoky se proto spouštějí z útočníka.
- Pravidlo na ICMP chytá i časovou značku z nmapu (ICMP typ 13).
- Varování `SYN-only to port(s) 22:22 w/o direction specified, disabling for toclient direction` je neškodné.
- Kernel Drops zůstaly po celou dobu na nule. Měření běžela v laboratoři s minimální zátěží.
