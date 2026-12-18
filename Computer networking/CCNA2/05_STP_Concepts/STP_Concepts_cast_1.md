---
aliases: [STP Concepts 1, STP koncepty 1]
---

# STP Concepts 

CCNA 2 (SRWE), modul 5, část 1. Navazuje na [[Inter_VLAN_Routing_cast_1]]. Viz [[STP protokol]].

- Dobře navržená síť **2. vrstvy** bude mít **redundantní [[switch|switche]] a cesty**, aby se zajistilo, že pokud jeden switch selže, bude k dispozici jiná cesta k jinému switchi pro předávání dat.
- Uživatelé sítě by nezaznamenali žádné přerušení služby.
- [[redundance|Redundance]] v hierarchickém návrhu sítě řeší problém [[single point of failure|jediného bodu selhání]], ale může vytvořit jiný druh problému, nazývaný **[[smyčka vrstvy 2|smyčky 2. vrstvy]]**.

Ethernetové lokální sítě ([[LAN]]) vyžadují **topologii bez smyček** s **jedinou cestou** mezi libovolnými dvěma zařízeními.

Protokol **[[STP protokol|Spanning Tree Protocol (STP)]]** je navržen speciálně k **eliminaci smyček vrstvy 2** ve vaší síti.




## Redundance a smyčky

- [[redundance|Redundance]] cest poskytuje více síťových služeb tím, že eliminuje možnost selhání z jediného bodu.
- Pokud existuje více cest mezi dvěma zařízeními v [[Ethernet|ethernetové]] síti a na switchích **není implementována spanning tree**, dochází ke **[[smyčka vrstvy 2|smyčce vrstvy 2]]**.
- Na rozdíl od **protokolů 3. vrstvy**, [[IPv4]] a [[IPv6]] (mají [[TTL]] / Hop Limit), Ethernet 2. vrstvy **neobsahuje mechanismus** pro rozpoznávání a eliminaci nekonečně se opakujících rámců.

**Vysílací bouře ([[broadcast storm]])** je abnormálně vysoký počet [[broadcast|vysílání]], které zahlcuje síť během určitého časového období.

Spanning tree je na switchích Cisco **ve výchozím nastavení povolen**, aby se zabránilo vzniku smyček na 2. vrstvě.




## Spanning Tree Algorithm

**Spanning Tree Algorithm** – algoritmus spanning tree (**[[STA]]**) vytváří topologii bez smyček výběrem jednoho **[[root bridge|kořenového mostu]]**, kde všechny ostatní switche určují jednu **nejlevnější cestu**.

![[sta-scenario-topology.png|500]]





### Algoritmus

1. Výběr **"[[root bridge|Root bridge]]"** (bridge = switch)
2. Každý switch si zvolí **jednu, nejméně nákladnou cestu** k tomuto "root bridge"
3. **Zablokují se redundantní cesty** (data nemohou tímto směrem odcházet ani přicházet)
4. Takto vznikne **topologie bez smyček** (vznikne topologie, kde existuje pouze jedna cesta od každého switche k root bridge)
5. V topologii stále existují redundantní cesty, tyto jsou ale **vypnuty**. V případě:
   - detekované chyby spojení (porucha kabeláže apod.),
   - poruchy zařízení (switch apod.),
   - nebo nově připojeného zařízení

   je **algoritmus opakován** (a např. redundantní cesta (cesty) jsou aktivovány).

Laboratorní úloha ala video 5.1.8




## Animace

<iframe src="https://animace-vault.netlify.app/stp-koncepty.html" width="100%" height="720" style="border:none"></iframe>




## Související

[[STP protokol]] · [[STA]] · [[root bridge]] · [[smyčka vrstvy 2]] · [[broadcast storm]] · [[redundance]] · [[single point of failure]] · [[switch]] · [[broadcast]] · [[Koncepty_prepinani]] · [[Jeremy's IT Lab – CCNA|videa Day 20–22]]

**Předchozí:** [[Inter_VLAN_Routing_cast_1]]
