---
name: Cybersecurity pojmy
---

# Cybersecurity pojmy – rozcestník

Přehled pojmů ve Slovníku, roztříděný podle typu.

## Útoky a útočníci

- [[kyberneticky_utok|Kybernetický útok]], [[caas|CaaS]]
- [[white_hat|White hat]], [[black_hat|Black hat]], [[grey_hat|Grey hat]]

## Modely bezpečnosti (obecné)

- [[cia_triada|CIA triáda]], [[dad_triada|DAD triáda]], [[parkerian_hexad|Parkerian Hexad]]
- [[autenticita|Autenticita]], [[nepopiratelnost|Nepopiratelnost]]
- [[tlp|TLP]]

## Formální bezpečnostní modely

- [[bell_lapadula|Bell-LaPadula]], [[biba|Biba]], [[clark_wilson|Clark-Wilson]]

## Principy návrhu a architektury

- [[defense_in_depth|Defense in Depth]], [[zero_trust|Zero Trust]], [[mikrosegmentace|Mikrosegmentace]]
- [[nejmensi_privilegium|Nejmenší privilegium]], [[minimalizace_utocneho_povrchu|Minimalizace útočného povrchu]]

## Řízení přístupu (Least Privilege)

- [[rbac|RBAC]], [[lua|LUA]], [[sandboxing|Sandboxing]], [[pam|PAM]], [[jit|JIT]], [[uac|UAC]], [[iam|IAM]]
- [[identifikace|Identifikace]], [[autentizace|Autentizace]], [[autorizace|Autorizace]]
- [[standardni_uzivatel|Standardní uživatel]], [[administrator|Administrátor]]

## Nmap a průzkum sítě

- Přehled příkazů: [[Nmap příkazy]]
- [[nmap|Nmap]], [[zjišťování živých hostitelů|Zjišťování živých hostitelů]]
- [[arp-scan]], [[masscan]], [[ping scan|Ping scan]]
- [[ICMP timestamp|ICMP timestamp]], [[ICMP address mask|ICMP address mask]], [[Wireshark]]
- [[TCP SYN ping]], [[TCP ACK ping]], [[UDP ping]], [[SYN]], [[RST]]
- [[segment sítě|Segment sítě]], [[podsíť|Podsíť]], [[reverzní DNS|Reverzní DNS]]
- Skenování portů: [[skenování portů]], [[stavy portů]], [[hlavička TCP]], [[FIN]], [[PSH]], [[URG]], [[časování skenování]]
- Typy skenů: [[TCP connect scan]], [[SYN scan]], [[UDP scan]], [[Null scan]], [[FIN scan]], [[Xmas scan]], [[Maimon scan]], [[ACK scan]], [[Window scan]], [[custom scan]], [[idle scan]]
- Obcházení: [[IP spoofing]], [[MAC spoofing]], [[decoy scan]], [[fragmentace paketů]], [[IP ID]], [[hlavička IP]], [[stavový firewall]], [[IDS]]
- Po skenu: [[detekce služeb]], [[detekce OS]], [[NSE]], [[Lua jazyk]], [[výstupní formáty Nmap]]

## Wireshark a analýza provozu

- Zápisy: [[01_Wireshark_Basics|Basics]], [[02_Wireshark_Packet_Operations|Packet Operations]], [[03_Wireshark_Traffic_Analysis|Traffic Analysis]], [[04_Wireshark_Video_Mastering|Video]]
- Souhrn: [[Wireshark souhrn]] · Přehled příkazů: [[Wireshark příkazy]] · Procvičení: [[Wireshark cvičení]]
- [[Wireshark]], [[PCAP]], [[promiskuitní režim|Promiskuitní režim]]
- Filtry: [[capture filter]], [[display filter]]
- Funkce: [[Follow Stream]], [[Expert Info]], [[SSLKEYLOGFILE]]
- Útoky v provozu: [[ARP poisoning]], [[DNS tunelování]], [[ICMP tunelování]]

## Tor a soukromí

- [[tor|TOR]], [[onion routing|Onion routing]]
- [[dark web|Dark web]], [[fingerprinting|Fingerprinting]]

## Hrozby a zranitelnosti

- Zápisy: [[01_Data_hrozba_riziko|Data, hrozba, riziko]], [[02_Kyberneticke_hrozby_a_CTI|Kybernetické hrozby a CTI]], [[03_Zaklady_zranitelnosti|Základy zranitelností]]
- Základní pojmy: [[hrozba|Hrozba]], [[zranitelnost|Zranitelnost]], [[riziko|Riziko]], [[APT]]
- Data: [[klasifikace dat|Klasifikace dat]], [[PII]], [[PHI]], [[SIEM]]
- Zranitelnosti: [[exploit|Exploit]], [[PoC]], [[CVE]], [[CVSS]], [[VPR]], [[NVD]], [[Exploit-DB]]
- Threat intelligence: [[CTI]], [[TTP]], [[OSINT]], [[IOC]], [[botnet|Botnet]], [[C2]]
- Nástroje: [[urlscan.io]], [[abuse.ch]], [[PhishTool]]
- E-mail: [[phishing|Phishing]], [[SPF]], [[DKIM]], [[DMARC]], [[sociální inženýrství|Sociální inženýrství]]
- Útoky a incidenty: [[únik dat|Únik dat]], [[ransomware|Ransomware]], [[SQL injection]], [[penetrační test|Penetrační test]], [[Version Disclosure]]
- Zákony a standardy: [[GDPR]], [[HIPAA]], [[PCI DSS]], [[NIST]], [[ISO 27001]], [[ENISA]]
- Ochrana: [[MFA]], [[hash|Hash]], [[DRP]], [[UTM]]
- CTI a OSINT nástroje: [[JA3]], [[YARA]], [[MISP]], [[ASN]], [[WHOIS]], [[Shodan]], [[URL]]

## Cyber Kill Chain

- Zápis: [[01_Cyber_Kill_Chain|Cyber Kill Chain]]
- Modely: [[Cyber Kill Chain]], [[MITRE ATT&CK]], [[Unified Kill Chain]]
- Průzkum a doručení: [[sběr e-mailů|Sběr e-mailů]], [[spearphishing|Spearphishing]], [[USB drop attack]], [[watering hole attack|Watering hole attack]]
- Příprava a zneužití: [[payload|Payload]], [[makro|Makro]], [[zero-day|Zero-day]], [[eskalace oprávnění|Eskalace oprávnění]]
- Instalace: [[backdoor|Backdoor]], [[perzistence|Perzistence]], [[web shell|Web shell]], [[Meterpreter]], [[timestomping|Timestomping]]
- Ovládání a akce: [[C2]], [[DNS tunelování]], [[laterální pohyb|Laterální pohyb]], [[exfiltrace|Exfiltrace]], [[Shadow Copy]]
- Hrozby: [[vnitřní hrozba|Vnitřní hrozba]]

## Sociální inženýrství a phishing

- Zápisy: [[01_SET_Social_Engineering_Toolkit|SET]], [[02_Gophish|Gophish]]
- Nástroje: [[SET]], [[Gophish]], [[Kali Linux]], [[website cloner|Website cloner]]
- Techniky: [[phishing|Phishing]], [[spearphishing|Spearphishing]], [[reverse shell|Reverse shell]], [[keylogger|Keylogger]], [[landing page|Landing page]]
