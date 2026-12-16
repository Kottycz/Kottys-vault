---
aliases: [Struktura operačních systémů, Struktura OS, Architektura OS, Architektury jader]
tags: [os]
---

# ARCHITEKTURA OS

> Přepis xmind mapy **01_STRUKTURA_OPERAČNÍCH_SYSTÉMŮ** (Teams) – stejná struktura jako v mapě, zkrácené do odrážek.

## STRUKTURA OS

U moderních OS je struktura navržená hlavně s ohledem na ==bezpečnost a stabilitu== celého systému.

### Hardwarová ochrana prostředků

- procesor umí vykonávat kód na **několika úrovních oprávnění** – každá určuje, které instrukce a operace jsou povolené
- na x86 jsou to ==čtyři okruhy (RING 0 až RING 3)==; ==čím nižší číslo, tím víc smí==
- okruh procesu určuje, jak smí přistupovat k chráněným prostředkům (paměť, I/O, některé instrukce procesoru)
- **Ring 0** – vše: přímá komunikace s hardwarem, řízení procesoru, tabulka vektorů přerušení, tabulka segmentů
- **Ring 1 a 2** – některé instrukce už zakázané; využívají je některé virtualizace (servery)
- **Ring 3** – nesmí nic, co by ovlivnilo OS, ani přímo komunikovat s hardwarem
- většina OS (i Windows) používá jen **2 okruhy**: **RING 0** pro jádro a ovladače, **RING 3** pro aplikace

![[Pasted image 20261001123504.png]]

### Režimy běhu procesů

Běh procesů se vždy dělí na dva režimy:

- **privilegovaný režim** (režim jádra, kernel mode) – běží **jádro** OS = Ring 0
- **uživatelský režim** (user mode) – běží **aplikace** = Ring 3; nemůžou nijak zasahovat do privilegované části

![[Pasted image 20261001123532.png|245]]

**Poznámka z hodiny (OPS)**

> [!abstract] Operační systém
> Co potřebujeme:
>
> - ==správce CPU== – `ring 0`
> - ==správce paměti== – `ring 0`
> - ==správce I/O== – `ring 0`
> - ==grafické rozhraní== **GUI** nebo **CLI** – stačí `ring 3`
> - ==souborový systém==

> [!tip] Ring 0 a Ring 3
> - Programy v `ring 0` říkáme ==kernel==
> - **Ring 0** = ==jádro==
> - **Ring 3** = ==aplikace==

### A jak to spolu souvisí

- **procesor** je hlavní nástroj OS – používá ho pro vlastní výpočty a dává ho k dispozici aplikacím
- jeho mechanismy (úrovně oprávnění) OS využívá k ochraně hardwaru před zákeřnými programy a k ochraně kódu jádra před změnami

![[Pasted image 20261001123708.png]]

### VYUŽITÍ RING 1 PŘI VIRTUALIZACI

- na hardware se nainstaluje vrstva ==HYPERVISOR== a teprve nad ni operační systémy
- **hypervisor** = rozhraní mezi hardwarem a hostovanými OS
  - k hardwaru: správa a optimální vytěžování (load balancing)
  - k OS: abstrakce hardwaru – každý OS má iluzi, že běží sám na své konfiguraci

![[Pasted image 20261001123623.png]]

#### PRINCIP VIRTUALIZACE

![[Pasted image 20261001123739.png]]

### ZÁKLADNÍ TYPY ARCHITEKTUR

Používají se pro systém jako celek i pro jeho části (jádro, vrstvy v jádře, ovladače, služby).

![[Pasted image 20261001123754.png]]

#### MONOLITICKÁ

- **nejjednodušší** struktura: **jádro** + **rozhraní** ke komunikaci s okolím
- jádro je obvykle **jeden soubor** (Linux: `/boot/vmlinuz`)
- funkce se za běhu rozšiřují **moduly** (knihovny, např. DLL)
- monolitické jsou jádra **UNIXU** a **WINDOWS NT** (i když mají přesnou vnitřní strukturu)

##### MS DOS

![[Pasted image 20261001124053.png]]

##### TRADIČNÍ UNIX

![[Pasted image 20261001124146.png]]

#### MICROKERNEL

- velmi **malé jádro** – jen **virtuální paměť, plánování vláken, obsluha výjimek, komunikace mezi procesy**
- ostatní (souborové systémy, síť, správce procesů a paměti, I/O) běží v **uživatelském režimu** jako aplikace
- **výhody:** ==vyšší stabilita==, menší nároky na vývojáře
  - pád jedné součásti neshodí celý systém (ovladač nemůže přepsat data jádra)
  - často stačí komponentu restartovat
  - méně kritického kódu

![[fba5ffd0d5c60f803acd8e23d938bd2bf80316df154a54c4cecd7c175f9a31b2.png]]



#### POROVNÁNÍ MONOLITIC-MICROKERNEL-HYBRID

![[2dd4f64029e8f74bf190689014312e626596b3eebcf64e8806fd67a60d14e9f4.png]]

## ZDROJE

- http://www.vmware.com/download/player/
- https://www.osboxes.org/vmware-images/
- http://www.vmware.com/appliances/

---

**Struktura OS:** [[01_STRUKTURA_OPERAČNÍCH_SYSTÉMŮ|Architektury OS]] · [[01a_Windows|Windows]] · [[01b_Unix|UNIX]] · [[01c_Linux|Linux]] · [[01d_Apple|Apple]] · [[01e_Android|Android]]
