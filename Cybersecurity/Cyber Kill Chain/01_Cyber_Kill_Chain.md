# Cyber Kill Chain

TryHackMe: **FGP-CYBER KILL CHAIN**. Rámec **[[Cyber Kill Chain]]** popisuje **7 fází**, kterými útočník prochází od průzkumu až po splnění cíle. Kdo pozná fázi útoku, může ho v ní zastavit.

## Úvod

- **Kill chain** je původně **vojenský pojem**: identifikace cíle → rozhodnutí a rozkaz k útoku → zničení cíle
- **Lockheed Martin** (bezpečnostní a letecká firma) ho v roce **2011** převzal pro kyberprostor
- útočník musí projít **všemi fázemi** – stačí ho zastavit v jediné a útok selže
- pomáhá pochopit útoky [[ransomware|ransomwaru]], narušení bezpečnosti a **[[APT]]**
- slouží k hledání **chybějících bezpečnostních kontrol** v síti firmy
- používají ho **SOC analytik, Security Researcher, Threat Hunter, Incident Responder**

### 7 fází

| # | Fáze (EN) | Česky | Co útočník dělá |
| :-- | :-- | :-- | :-- |
| 1 | **Reconnaissance** | Průzkum | sbírá informace o oběti |
| 2 | **Weaponization** | Příprava | vyrobí „zbraň" (malware + exploit) |
| 3 | **Delivery** | Doručení | dostane zbraň k oběti |
| 4 | **Exploitation** | Zneužití | spustí exploit, získá přístup |
| 5 | **Installation** | Instalace | zajistí si trvalý přístup |
| 6 | **Command & Control** | Ovládání | ovládá oběť na dálku |
| 7 | **Actions on Objectives** | Akce | splní svůj cíl (data, sabotáž) |

V roomce provází všemi fázemi útočník s pseudonymem **„Megatron"**.

## 1. Reconnaissance (Průzkum)

- **průzkum** = zjišťování a shromažďování informací o systému a oběti, pro útočníka je to **fáze plánování**
- prvním krokem je **[[OSINT]]** – informace z veřejných zdrojů (velikost firmy, e-maily, telefony, zaměstnanci)
- cíl: najít **nejlepší cíl útoku**

**[[sběr e-mailů|Sběr e-mailů]] (email harvesting)** = získávání e-mailových adres z veřejných, placených nebo bezplatných služeb, hlavně pro [[phishing]].

| Nástroj | K čemu |
| :-- | :-- |
| **theHarvester** | e-maily, jména, subdomény, IP adresy a URL z veřejných zdrojů |
| **Hunter.io** | kontaktní údaje spojené s doménou |
| **OSINT Framework** | sbírka OSINT nástrojů podle kategorií (webové rozhraní) |
| **sociální sítě** | LinkedIn, Facebook, Twitter, Instagram – informace o lidech a firmě |

## 2. Weaponization (Příprava)

- Megatron nechce s obětí přímo komunikovat, vyrábí **„zbraň"**
- podle Lockheed Martin = **malware + exploit v jednom doručitelném balíčku ([[payload]])**
- běžní útočníci: automatizované nástroje nebo nákup malwaru na **[[dark web|DarkWebu]]**
- sofistikovaní a státní **APT**: vlastní malware, aby **unikl detekci**

| Pojem | Význam |
| :-- | :-- |
| **[[malware]]** | program navržený k poškození, narušení nebo neoprávněnému přístupu |
| **[[exploit]]** | kód, který zneužije zranitelnost k neoprávněné činnosti |
| **payload** | škodlivý kód, který útočník spustí v systému |

**Megatronova volba:** koupí hotový payload na DarkWebu a ušetří čas na další fáze.

Co může útočník v této fázi udělat:

- infikovaný dokument **Microsoft Office** se škodlivým **[[makro|makrem]]** nebo skriptem **VBA**
- škodlivý payload nebo **[[červ (malware)|červ]]** nahraný na **USB disky**, rozhozené na veřejných místech
- připravit techniku **[[C2]]** (Command and Control) k ovládání napadených počítačů
- implementovat **[[backdoor]] (zadní vrátka)** – přístup, který obchází bezpečnostní mechanismy

## 3. Delivery (Doručení)

Jak přenést payload k oběti:

- **phishingový e-mail** – na více lidí nebo cíleně na jednoho (**[[spearphishing]]**)
  - *příklad:* Megatron zjistí, že **Nancy** (prodej, firma A) lajkuje na LinkedIn příspěvky **Scotta** (firma B) → pošle jí e-mail za Scotta z podobné domény s předmětem **„Faktura"** a payloadem v příloze
- **infikované USB disky** na veřejných místech (kavárna, parkoviště, ulice)
  - **[[USB drop attack]]** – USB s logem firmy poslané jako „dárek od zákazníka"
- **[[watering hole attack]]** – útočník napadne web, který **cílová skupina lidí** pravidelně navštěvuje, a přesměruje je na škodlivou stránku
  - zneužije známou zranitelnost webu, oběti láká „neškodnými" e-maily s odkazem
  - *příklad:* vyskakovací okno chce stáhnout falešné rozšíření prohlížeče

## 4. Exploitation (Zneužití)

- k přístupu musí útočník **zneužít zranitelnost**
- Megatron poslal **dva phishingové e-maily**:
  - odkaz na **falešnou přihlašovací stránku Office 365**
  - **příloha s makrem**, která po otevření spustí **ransomware**
  - dvě oběti klikly a otevřely soubor
- po získání přístupu může útočník zneužít další zranitelnosti k **[[eskalace oprávnění|eskalaci oprávnění]]** nebo pohybu po síti

**[[zero-day|Zero-day exploit]]** = útok na chybu, o které **výrobce ani antiviry ještě nevědí** a není opravená (podle FireEye).

Jak útočník spouští exploity:

- oběť otevře přílohu nebo klikne na odkaz
- **zero-day** exploit
- zranitelnosti v softwaru, hardwaru nebo **lidské chyby**
- zranitelnost serveru

## 5. Installation (Instalace)

- útočník chce přístup **obnovit**, když ztratí spojení, je odhalen nebo je systém opraven
- proto instaluje **perzistentní backdoor** → **[[perzistence]]** = trvalý přístup

Způsoby perzistence:

| Technika | Popis |
| :-- | :-- |
| **[[web shell]]** | škodlivý skript (ASP, PHP, JSP) na webovém serveru, těžko se detekuje (`.php`, `.asp`, `.aspx`, `.jsp`) |
| **backdoor na počítači oběti** | např. **[[Meterpreter]]** (payload z Metasploitu) – interaktivní shell na dálku |
| **Windows služby** | vytvoření nebo úprava služby, která spouští payload – **T1543.003** v **[[MITRE ATT&CK]]**; nástroje **sc.exe** a **Reg**; služba se maskuje známým názvem |
| **Run keys / Po spuštění** | záznam v **Registry Run Keys** nebo ve složce **Po spuštění** → payload se spustí při každém přihlášení |

**[[timestomping|Timestomping]]** = úprava **časových razítek** souboru (vytvoření, změna, přístup), aby malware vypadal jako legitimní a unikl forenzní analýze.

## 6. Command & Control (Ovládání)

- Megatron otevře přes malware kanál **C2** a ovládá oběť na dálku
- **C2 beaconing** = infikované zařízení **pravidelně komunikuje** s C2 serverem útočníka
- po navázání spojení má útočník **plnou kontrolu**
- dřív se používal **IRC** – dnes se snadno detekuje, proto už není běžný

| Kanál C2 | Proč |
| :-- | :-- |
| **[[HTTP]] (port 80), [[HTTPS]] (port 443)** | škodlivý provoz se schová mezi legitimní, projde [[firewall|firewallem]] |
| **[[DNS]]** | oběť posílá DNS dotazy na server útočníka = **[[DNS tunelování|DNS Tunneling]]** |

## 7. Actions on Objectives (Akce)

S přímým přístupem může útočník:

- sbírat **přihlašovací údaje** uživatelů
- **eskalace oprávnění** (např. z pracovní stanice na **správce domény** přes chybu v konfiguraci)
- **interní průzkum** – hledat zranitelnosti interního softwaru
- **[[laterální pohyb]]** po firemní síti
- sbírat a **[[exfiltrace|exfiltrovat]]** citlivá data
- mazat **zálohy** a **[[Shadow Copy|stínové kopie]]**
- přepsat nebo poškodit data

**Shadow Copy (stínová kopie)** = technologie Microsoftu ve **Windows**, vytváří záložní kopie (snímky) souborů nebo svazků, i když se právě používají. Ransomware je maže, aby oběť nemohla data obnovit.

## Praktická analýza – útok na Target

- útok začal **27. 11. 2013**, Target ho potvrdil **19. 12. 2013**
- zasaženo asi **40 milionů** kreditních a debetních karet (27. 11. – 15. 12. 2013)
- vyrovnání **18,5 milionu dolarů** – největší vyrovnání za únik dat v historii (podle roomky)

Úkol: přiřadit techniky do fází kill chainu (statický web):

| Fáze | Technika ze cvičení |
| :-- | :-- |
| Weaponization | **powershell** |
| Delivery | **spearphishing attachment** |
| Exploitation | **exploit public-facing application** |
| Installation | **dynamic linker hijacking** |
| Command & Control | **fallback channels** |
| Actions on Objectives | **data from local system** |

## Nevýhody Cyber Kill Chain

- poslední aktualizace **2011** (rok vzniku) → **bezpečnostní mezery**
- navržený na **ochranu perimetru sítě a proti malwaru**, dnešní útočníci kombinují různé **[[TTP]]**
- útočníci obcházejí obranu změnou **hashů souborů a IP adres** → firmy nasazují detekci s **AI**
- **nepozná [[vnitřní hrozba|vnitřní hrozby]] (insider threats)**
  - CISA: zaměstnanec zneužije svůj oprávněný přístup nebo znalost organizace k jejímu poškození
- doporučení: kombinovat s **MITRE ATT&CK** a **[[Unified Kill Chain]]**

## Do hodiny: Megatronovy nástroje a techniky

| Fáze | Nástroje a techniky |
| :-- | :-- |
| Průzkum | theHarvester, Hunter.io, OSINT Framework, sociální sítě, sběr e-mailů |
| Příprava | payload z DarkWebu, makro / VBA v Office, červ na USB, backdoor |
| Doručení | spearphishing („Faktura"), USB drop attack, watering hole |
| Zneužití | falešný login Office 365, makro → ransomware, zero-day |
| Instalace | web shell, Meterpreter, Windows služba (sc.exe), Run keys, timestomping |
| Ovládání | C2 beaconing přes HTTP/HTTPS (80/443), DNS tunneling |
| Akce | sběr hesel, eskalace oprávnění, laterální pohyb, exfiltrace, mazání Shadow Copy |

## Otázky z místnosti

| Otázka | Odpověď |
| :-- | :-- |
| Nástroj s webovým rozhraním, který zpřístupňuje OSINT nástroje | **OSINT Framework** |
| Proces shromažďování e-mailů během průzkumu | **Sběr e-mailů** |
| Skupina příkazů v dokumentech Office (automatizace, zneužívá se) | **Makro** |
| Útok na web, který skupina lidí pravidelně navštěvuje | **Watering hole attack** |
| Útok na zranitelnost, o které výrobci nevědí | **Zero-day Exploit** |
| Úprava časových atributů souboru | **Timestomping** |
| Škodlivý skript na webovém serveru pro udržení přístupu | **Web shell** |
| C2 přes pravidelné DNS dotazy na doménu útočníka | **DNS Tunneling** |
| Technologie Windows pro snímky souborů i za běhu | **Shadow Copy** |
| Flag z praktické analýzy (Target) | **THM{7HR347_1N73L_12_4w35om3}** |

## Související

- [[01_Data_hrozba_riziko]], [[02_Kyberneticke_hrozby_a_CTI]], [[03_Zaklady_zranitelnosti]]
- [[reconnaissance]] (Computer networking) – průzkum z pohledu sítí
