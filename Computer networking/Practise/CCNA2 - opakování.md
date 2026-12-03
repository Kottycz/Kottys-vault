# CCNA2 – opakování

Souhrn: [[Priprava na test CCNA2]]. Nejdřív odpověz sám, řešení je dole.

1. Jaké je pořadí bootu switche?
2. Co uděláš, když switch nemá IOS a skončí v `switch:`?
3. Proč je SVI VLAN 99 ve stavu down/down, i když má IP a `no shutdown`?
4. Odkud switch zná IPv6 výchozí bránu?
5. Na jaké rychlosti už nejde half-duplex?
6. Co musí platit, aby fungoval Auto-MDIX?
7. Rozhraní je **up**, line protocol **down**. Co to znamená?
8. Na které straně linky uvidíš late collisions při duplex mismatch?
9. Jaká je minimální a maximální velikost ethernetového rámce?
10. Vyjmenuj 6 kroků konfigurace SSH.
11. Kterým příkazem povolíš na VTY jen SSH?
12. Jaké dva záznamy vzniknou ve směrovací tabulce pro jedno up/up rozhraní?
13. Co udělá switch s rámcem, jehož cílovou MAC nemá v tabulce?
14. Jak dlouho drží switch záznam v tabulce MAC adres?
15. Které zařízení rozdělí broadcast doménu?
16. Jaké jsou rozsahy normálních a rozšířených VLAN? Kde se ukládají?
17. Jak velký je tag 802.1Q a co je nativní VLAN?
18. Dva switche s porty v `dynamic auto`. Vznikne trunk?
19. Jaké jsou 3 způsoby směrování mezi VLAN?
20. Napiš konfiguraci podrozhraní pro VLAN 20 s adresou 192.168.20.1/24 na G0/0/1.

---

## Řešení

1. POST → boot loader → CPU → flash → IOS.
2. Boot loader: `flash_init`, `dir flash:`, nastavit `BOOT=flash:…bin`, `boot`. Do boot loaderu přes podržení tlačítka Mode při zapnutí.
3. VLAN 99 neexistuje nebo v ní není žádný aktivní port.
4. Z router advertisement (RA).
5. 1 Gb/s (a víc) – jen full-duplex.
6. Speed i duplex na rozhraní musí být auto.
7. Fyzická vrstva OK, linková ne: nesoulad enkapsulace, druhá strana error-disabled nebo HW problém.
8. Na straně s half-duplex.
9. 64 B a 1518 B (menší = runt, větší = giant).
10. `show ip ssh` → `ip domain-name` → `crypto key generate rsa` → `username … secret …` → `line vty` + `transport input ssh` + `login local` → `ip ssh version 2`.
11. `transport input ssh`.
12. C (připojená síť) a L (adresa rozhraní, /32 nebo /128).
13. Pošle ho na všechny porty kromě příchozího (neznámý unicast).
14. 5 minut (výchozí).
15. Router (zařízení vrstvy 3), logicky ji rozdělí i VLAN.
16. 1–1005 a 1006–4094, soubor `vlan.dat` ve flash.
17. 4 B; nativní VLAN = VLAN pro rámce bez tagu na trunku, výchozí VLAN 1.
18. Ne, auto + auto = access.
19. Legacy, Router-on-a-Stick, L3 switch se SVI.
20.
```
R1(config)# interface g0/0/1.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
R1(config)# interface g0/0/1
R1(config-if)# no shutdown
```
