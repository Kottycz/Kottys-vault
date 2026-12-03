# Příprava na test CCNA2

Souhrn modulů 1–4 ze zápisků. Kontrolní otázky: [[CCNA2 - opakování]]. Celé zápisky: [[Basic_Device_Configuration]], [[Koncepty_prepinani]], [[VLAN_cast_1]], [[VLAN_cast_2]], [[Inter_VLAN_Routing_cast_1]].

---

## Modul 1 – Basic Device Configuration

### Boot switche

**POST → boot loader → CPU → flash → IOS.** Boot loader hledá IOS podle proměnné **BOOT** (`boot system`, `show boot`).

Obnova (chybí IOS / zapomenuté heslo): držet tlačítko **Mode** při zapnutí → prompt `switch:` → `flash_init`, `dir flash:`, `set`, `boot`.

### LED

| LED | Zapamatuj |
| :-- | :-- |
| SYST | zelená OK, oranžová = napájení je, ale chyba |
| port – zelená | link |
| port – bliká zelená | aktivita |
| port – střídá zelená/oranžová | chyba linku |
| port – oranžová | blokovaný (STP), ~30 s po zapojení normální |
| SPEED | zhasnutá 10, zelená 100, bliká 1000 Mb/s |
| DUPLX | zelená full, zhasnutá half |

**Mode** přepíná, co LED portů ukazují.

### Správa switche – SVI

- vzdálená správa = **SVI** s IP + maskou, ze vzdálené sítě navíc **default gateway**,
- výchozí je VLAN 1, best practice **jiná VLAN** (např. 99),
- SVI je **up/up**, jen když VLAN existuje a je v ní aktivní port,
- IPv6 brána se nenastavuje, switch ji zjistí z **RA**,
- IP na SVI je jen pro správu, switch podle ní **nesměruje**.

```
S1(config)# interface vlan 99
S1(config-if)# ip address 172.17.99.11 255.255.255.0
S1(config-if)# no shutdown
S1(config)# ip default-gateway 172.17.99.1
```

### Duplex, rychlost, Auto-MDIX

- **full** = oba směry naráz, bez kolizí; **half** = střídání, kolize (huby),
- **1 Gb/s jen full-duplex**, optika vždy full,
- u serverů/switchů/routerů nastavit ručně (`duplex full`, `speed 100`), auto se hodí, když nevíš, co je naproti,
- **Auto-MDIX** (`mdix auto`) pozná přímý/křížený kabel, funguje jen se **speed a duplex auto**, na 2960 zapnuté defaultně.

### show interfaces – stav a chyby

| Výstup | Znamená |
| :-- | :-- |
| up / up | v pořádku |
| up / down | nesoulad enkapsulace, druhá strana error-disabled, HW |
| down / down | kabel nezapojen, problém s rozhraním |
| administratively down | `shutdown` |

První stav = **fyzická vrstva**, line protocol = **linková vrstva** (keepalive).

| Chyba | Zapamatuj |
| :-- | :-- |
| runt | rámec **< 64 B** |
| giant | rámec **> 1518 B** |
| CRC | nesedí checksum → šum, kabel, EMI |
| collisions | na half normální, na full nikdy |
| late collisions | po **512 bitech** → dlouhý kabel nebo **duplex mismatch** (vidíš na straně half) |

### SSH – 6 kroků

1. `show ip ssh` (IOS musí mít **k9**)
2. `ip domain-name cisco.com`
3. `crypto key generate rsa` (modulus 1024)
4. `username admin secret ccna`
5. `line vty 0 15` → `transport input ssh` + `login local`
6. `ip ssh version 2`

Předpoklad: vlastní hostname. Telnet = TCP **23**, čistý text; SSH = TCP **22**, šifrované. Ověření `show ip ssh`, `show ssh`. Vypnutí SSH: `crypto key zeroize rsa`.

### Router – základ a dual-stack

- vždy hostname, `enable secret`, hesla na console a vty, `service password-encryption` (jen slabé typ 7), `banner motd #…#`, uložit,
- rozhraní: `description`, `ip address`, `ipv6 address …/64`, **`no shutdown`** (router má rozhraní defaultně vypnutá),
- **loopback** – virtuální, pořád up, pro testování.

### Ověření přímo připojených sítí

- `show ip interface brief` / `show ipv6 interface brief` (IPv6 ukáže i **LLA FE80::**),
- `show ip route`: **C** = připojená síť, **L** = adresa rozhraní (/32, u IPv6 /128). Každé up/up rozhraní = **C + L**,
- filtry: `| include`, `| exclude`, `| begin`, `| section`; `terminal length 0` = bez stránkování.

---

## Modul 2 – Koncepty přepínání

- switch rozhoduje podle **vstupního portu a cílové MAC**,
- tabulka MAC adres = **CAM** tabulka,
- **učí se ze zdrojové MAC**: nová → přidá; známá → obnoví časovač (**5 minut**); známá na jiném portu → přepíše port,
- cílová MAC v tabulce → ven jen jedním portem; **není v tabulce → všude kromě příchozího (neznámý unicast)**; broadcast a multicast → taky všude kromě příchozího,
- metody: **store-and-forward** a **cut-through**,
- **kolizní doména** = segment se sdílenou šířkou pásma (huby); full-duplex ji eliminuje,
- **broadcast doména** = propojené switche tvoří jednu; rozdělí ji jen **router** (vrstva 3); router dělí i kolizní domény; propojením switchů se broadcast doména **zvětší**,
- full-duplex je **nutný od 1 Gb/s**.

---

## Modul 3 – VLAN

- VLAN = logická **broadcast doména**, nezávislá na fyzickém umístění,
- broadcast z jedné VLAN se do jiné nedostane,
- port patří do **jedné** VLAN (výjimka: IP telefon, trunk k jinému switchi),
- typy: **Default, Data, Native, Management, Voice**,
- rozsahy: normální **1–1005**, rozšířený **1006–4094**, uloženo ve **flash** v `vlan.dat`,
- **trunk** = přenáší všechny VLAN mezi switchi; rámce se značí **802.1Q** tagem (**4 B**),
- **nativní VLAN** = neoznačený rámec na trunku, výchozí **VLAN 1**,
- **VTP** synchronizuje databázi VLAN.

```
S1(config)# vlan 10
S1(config-vlan)# name Kancelare
S1(config)# interface fa0/5
S1(config-if)# switchport mode access
S1(config-if)# switchport access vlan 10
S1# show vlan brief
```

Smazání: `no vlan 10`; všechny VLAN: `delete flash:vlan.dat`. Tovární stav: `erase startup-config` + `delete vlan.dat` + reload.

### Trunk

```
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 99
S1(config-if)# switchport trunk allowed vlan 10,20,99
S1# show interfaces fa0/1 switchport
S1# show interfaces trunk
```

### DTP

- vyjednává trunk, jen **point-to-point**, jen Cisco,
- `switchport mode dynamic auto` – udělá trunk, když o něj soused požádá,
- `switchport mode trunk` – vždy trunk,
- `switchport nonegotiate` – vypne DTP (k zařízení, které DTP neumí),
- ověření `show dtp interfaces`.

Tabulka kombinací (v PDF chyběla, je z mého výkladu ve Slovníku, ověř u učitele):

| | auto | desirable | trunk | access |
| :-- | :-- | :-- | :-- | :-- |
| **auto** | access | trunk | trunk | access |
| **desirable** | trunk | trunk | trunk | access |
| **trunk** | trunk | trunk | trunk | nefunkční |
| **access** | access | access | nefunkční | access |

Chyták: **auto + auto = access**.

---

## Modul 4 – Inter-VLAN Routing

- bez routeru nebo **L3 switche** spolu VLAN nekomunikují,
- 3 možnosti: **legacy** (port routeru na každou VLAN), **Router-on-a-Stick**, **L3 switch se SVI**.

### Router-on-a-Stick

- **jedno** fyzické rozhraní routeru jako trunk 802.1Q, pro každou VLAN **podrozhraní**,
- rámec s tagem přijme podrozhraní **zdrojové VLAN**, router směruje podle **cílové IP** a pošle ho přes podrozhraní **cílové VLAN** s novým tagem,
- provoz mezi VLAN jde **tam a zpátky po jednom kabelu** → úzké hrdlo.

```
R1(config)# interface g0/0/1.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config)# interface g0/0/1
R1(config-if)# no shutdown
```

Port switche do routeru = **trunk**. Brána PC = IP podrozhraní své VLAN. Ověření: `show ip route`, `show ip interface brief`, `show interfaces trunk`.

### L3 switch

Pro každou VLAN **SVI** (stejná role jako podrozhraní u routeru), směruje **uvnitř switche**, provoz nejde ven na router.

![[inter-vlan-tabule.png]]

---

## Chytáky na test

- 1 Gb/s = jen full-duplex; Auto-MDIX potřebuje speed i duplex auto
- late collisions → duplex mismatch / dlouhý kabel
- up/down ≠ down/down ≠ administratively down
- SVI down, dokud neexistuje VLAN s aktivním portem
- IPv6 brána switche se bere z RA
- broadcast doménu rozdělí jen router (nebo VLAN), switch ne
- neznámý unicast → všechny porty kromě příchozího
- MAC záznam vyprší po 5 minutách
- 802.1Q tag = 4 B, nativní VLAN bez tagu, výchozí VLAN 1
- VLAN normální 1–1005, rozšířené 1006–4094, `vlan.dat` ve flash
- DTP auto + auto = access
- Router-on-a-Stick: bez `no shutdown` na fyzickém rozhraní nejede nic
