---
aliases: [Modul 04, Active Directory, M04]
---

# Modul 04 – Active Directory

Prázdná doména z [[01_AD_DS|Modulu 01]] dostane **strukturu školy**: strom [[OU]], 14 bezpečnostních skupin, 10 uživatelů, domovské složky `H:` a [[kočovný profil|kočovné profily]]. Nakonec se **PC1-WIN** připojí do domény. Všechno se dělalo **v GUI** ([[ADUC]], Průzkumník, `sysdm.cpl`), PowerShell jen na kontrolu.

> [!info] OU vs skupina
> **[[OU]]** = kde objekt **leží** (vždy jen v jedné) → třídění a [[GPO]]. **Skupina** = čeho je účet **členem** (může jich být víc) → oprávnění. Model [[AGDLP]] (skupiny `DL_` až v Modulu 6/7).

Předchozí: [[03_DNS|Modul 03]]

| | Hodnota |
| :-- | :-- |
| Doména | `kotrba.cyberschool.internal` (NetBIOS `KOTRBA`) |
| Správa | jen vestavěný `Administrator` – žádný osobní admin účet |
| Heslo účtů | `Pa55w.rd`, **odškrtnuté** *User must change password at next logon* |
| Domovské složky | `C:\home` → `\\SRV1-DC\home$\%username%`, disk **H:** |
| Profily | `C:\profiles` → `\\SRV1-DC\profiles$\%username%` |

---

## SRV1-DC

### 1. Struktura OU

**Server Manager → Tools → Active Directory Users and Computers** → pravým na doménu → **New → Organizational Unit**. Nechat zaškrtnuté **Protect container from accidental deletion**.

```
kotrba.cyberschool.internal
└── Skola
    ├── Zamestnanci   → Ucitele, Vedeni, THP
    ├── Studenti      → Gymnazium-8lete, Gymnazium-4lete, Elektrotechnika, Informatika
    ├── Pocitace      → Servery, Klienti-Ucebny, Klienti-Kancelare
    ├── Skupiny
    └── Sluzebni-ucty
```
- kořenová OU **Skola** odděluje naše objekty od výchozích kontejnerů `Users`/`Computers` – na kontejner **nejde nalinkovat GPO**
- **Studenti po oborech**, ne po ročnících (ročník se každý rok mění)
- **View → Advanced Features** ukáže ochranu na kartě *Object*

**Kontrola:** 16 OU (Skola + 15), všude `ProtectedFromAccidentalDeletion = True`
```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=Skola,DC=kotrba,DC=cyberschool,DC=internal" -Properties ProtectedFromAccidentalDeletion | Select-Object Name, ProtectedFromAccidentalDeletion
```

### 2. Skupiny

V OU **Skupiny** → **New → Group**, všechny **Global** + **Security**, prefix `GG_`.

| Skupina | Členové |
| :-- | :-- |
| `GG_Studenti` | `GG_Studenti_G8`, `_G4`, `_EL`, `_IT` (**vnořené skupiny**) |
| `GG_Studenti_G8` | lucie.student, ondrej.student |
| `GG_Studenti_G4` | adam.student, klara.student |
| `GG_Studenti_EL` | tomas.student |
| `GG_Studenti_IT` | eva.student |
| `GG_Zamestnanci` | `GG_Ucitele`, `GG_THP`, `GG_Vedeni` (**vnořené skupiny**) |
| `GG_Ucitele` | jana.teacher, petr.teacher |
| `GG_Vedeni` | karel.zamestnanec |
| `GG_THP` | marie.zamestnanec |
| `GG_Sekretariat` | marie.zamestnanec |
| `GG_PK_Informatika` | jana.teacher |
| `GG_PK_Matematika` | petr.teacher |
| `GG_PK_Jazyky` | – (prázdná) |
| `GG_IT-Sprava` | – (prázdná) |

- **vnoření** = skupina ve skupině → žák je přímo jen v oborové skupině, do `GG_Studenti` se dostane přes ni
- uživatel se do skupiny **přidává** (členství), **vnořuje** se jen skupina do skupiny
- vnoření: skupina → **Properties → Members → Add** → napsat jméno skupiny

> [!warning] Moje chyba
> Do `GG_Studenti` jsem nejdřív přidal skupiny zaměstnanců → **Remove** a přidat 4 oborové skupiny.

**Kontrola:**
```powershell
Get-ADGroupMember GG_Studenti -Recursive | Select-Object SamAccountName     # 6 žáků
Get-ADGroupMember GG_Zamestnanci -Recursive | Select-Object SamAccountName  # jana, petr, karel, marie
```

### 3. Uživatelé

V cílové OU → **New → User**. Logon name `jmeno.role`, UPN `@kotrba.cyberschool.internal`, heslo `Pa55w.rd`, **odškrtnout** *User must change password at next logon* (v ostrém provozu by bylo zaškrtnuté).

| Účet | Jméno | OU | Skupiny |
| :-- | :-- | :-- | :-- |
| jana.teacher | Jana Nováková | Zamestnanci\Ucitele | GG_Ucitele, GG_PK_Informatika |
| petr.teacher | Petr Dvořák | Zamestnanci\Ucitele | GG_Ucitele, GG_PK_Matematika |
| karel.zamestnanec | Karel Dlouhý | Zamestnanci\Vedeni | GG_Vedeni |
| marie.zamestnanec | Marie Kučerová | Zamestnanci\THP | GG_THP, GG_Sekretariat |
| lucie.student | Lucie Horáková | Studenti\Gymnazium-8lete | GG_Studenti_G8 |
| ondrej.student | Ondřej Malý | Studenti\Gymnazium-8lete | GG_Studenti_G8 |
| adam.student | Adam Beneš | Studenti\Gymnazium-4lete | GG_Studenti_G4 |
| klara.student | Klára Veselá | Studenti\Gymnazium-4lete | GG_Studenti_G4 |
| tomas.student | Tomáš Král | Studenti\Elektrotechnika | GG_Studenti_EL |
| eva.student | Eva Svobodová | Studenti\Informatika | GG_Studenti_IT |

- víc účtů naráz: **Ctrl+klik** → pravým → **Add to a group**
- každý účet má automaticky primární skupinu **Domain Users**

### 4. Domovské složky – `home$`

1. `C:\home` → **Properties → Sharing → Advanced Sharing** → název **`home$`**, **Permissions**: Everyone = **Full Control**
2. **Security → Advanced → Disable inheritance** → *Convert* → odebrat **Users**
3. **Add → Authenticated Users** → *Applies to:* **This folder only** → **Read & execute**

- **`$`** = [[skryté sdílení]] → `home$` není vidět v seznamu na `\\SRV1-DC`; kdo zná cestu, připojí se
- do cizí složky nepustí **[[NTFS]]** oprávnění, ne `$` → **`$` skrývá, NTFS chrání**
- sdílení pustí dovnitř přes síť (Everyone FC), **NTFS rozhoduje**, kam konkrétně
- podsložky uživatelů vytvoří ADUC sám (krok 6) a dá jim **Full Control jen pro majitele**

### 5. Profily – `profiles$`

1. `C:\profiles` → sdílení **`profiles$`**, Everyone = **Full Control**
2. **Security → Advanced → Disable inheritance** → *Convert* → odebrat **Users**, nechat **CREATOR OWNER**
3. **Add → Authenticated Users** → **This folder only** → *Show advanced permissions*: **Traverse folder**, **List folder**, **Read attributes**, **Create folders**

```
C:\profiles BUILTIN\Administrators:(OI)(CI)(F)
            NT AUTHORITY\SYSTEM:(OI)(CI)(F)
            CREATOR OWNER:(OI)(CI)(IO)(F)
            NT AUTHORITY\Authenticated Users:(S,RD,AD,X,RA)
```
- **CREATOR OWNER (F)** = kdo složku založí, má nad ní plnou kontrolu (Eva nad `eva.student.V6`); `(IO)` = jen pro to, co vznikne uvnitř
- **Authenticated Users** bez `(OI)(CI)` = jen samotná `C:\profiles`: smí si **vytvořit svou složku** (`AD`), projít a vypsat ji
- **proč ne Full Control:** zdědil by se do podsložek → každý by mohl číst, měnit i mazat cizí profily

### 6. Profil a H: u účtů

Označit všechny uživatele v jedné OU → pravým → **Properties → Profile**:
- **Profile path:** `\\SRV1-DC\profiles$\%username%`
- **Home folder → Connect:** `H:` → `\\SRV1-DC\home$\%username%`

- `%username%` → každému se doplní jeho jméno
- **`.V6`** do cesty nepsat, přidá ji Windows sám (verze profilu)
- hromadné Properties **nejdou v okně Find** → dělat po OU v hlavním okně ADUC
- po uložení vznikne v `C:\home` 10 složek

**Kontrola:**
```powershell
Get-SmbShare -Name 'home$', 'profiles$' | Select-Object Name, Path
icacls C:\home
icacls C:\profiles
Get-ADUser eva.student -Properties HomeDrive, HomeDirectory, ProfilePath | Select-Object HomeDrive, HomeDirectory, ProfilePath
```

---

## PC1-WIN

### 7. DNS před připojením

Bez DNS na řadič PC1 doménu **nenajde** – řadič hledá přes [[SRV záznam]] v `_msdcs`.

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet1" -AddressFamily IPv4   # 192.168.16.10
nslookup -type=SRV _ldap._tcp.dc._msdcs.kotrba.cyberschool.internal
```
- `Ethernet0` (NAT) má `1.1.1.1` → **nesahat**, viz [[Rules]]
- čas se nesmí lišit o víc než **5 minut** ([[Kerberos]])

### 8. Připojení do domény

**Win+R → `sysdm.cpl` → Change** → *Member of*: **Domain** `kotrba.cyberschool.internal` → přihlásit `KOTRBA\Administrator` → **restart**.

- vznikne **počítačový účet** v kontejneru `Computers` + [[secure channel]] mezi PC a řadičem

### 9. Přesun do OU

Na **SRV1-DC** v ADUC: `Computers` → `PC1-WIN` → pravým → **Move** → `Skola\Pocitace\Klienti-Ucebny`.

```powershell
Get-ADComputer PC1-WIN | Select-Object DistinguishedName
# CN=PC1-WIN,OU=Klienti-Ucebny,OU=Pocitace,OU=Skola,DC=kotrba,DC=cyberschool,DC=internal
```

### 10. Test přihlášení

Přihlásit a **odhlásit** postupně `eva.student`, `lucie.student`, `jana.teacher`, `karel.zamestnanec` (*Other user* → `KOTRBA\eva.student` nebo UPN).

- Eva má **H:** → `\\SRV1-DC\home$\eva.student` a může zapisovat
- do `\\SRV1-DC\home$\tomas.student` → **Access denied**
- po **odhlášení** vznikne `C:\profiles\eva.student.V6` – během práce je profil lokálně na PC1 (`C:\Users\eva.student`), na server se zkopíruje až při odhlášení

**Kontrola (jako eva, PowerShell bez správce):**
```powershell
whoami                                                    # kotrba\eva.student
Get-PSDrive H | Format-Table Name, DisplayRoot -AutoSize
"test" | Out-File \\SRV1-DC\home$\tomas.student\cizi.txt  # Access denied
```

---

## Rychlá kontrola

> [!example]- SRV1-DC
> ```powershell
> Get-ADOrganizationalUnit -Filter * -SearchBase "OU=Skola,DC=kotrba,DC=cyberschool,DC=internal" | Measure-Object   # 16
> Get-ADGroup -Filter * -SearchBase "OU=Skupiny,OU=Skola,DC=kotrba,DC=cyberschool,DC=internal" | Select-Object Name, GroupScope, GroupCategory
> Get-ADGroupMember GG_Studenti -Recursive | Select-Object SamAccountName
> Get-ADPrincipalGroupMembership eva.student | Select-Object Name   # jen přímé členství: Domain Users, GG_Studenti_IT
> Get-ChildItem C:\home, C:\profiles -Directory
> Get-ADComputer PC1-WIN | Select-Object DistinguishedName
> ```

---

**Teorie:** [[04a_Navrh_OU]] · [[04b_Skupiny_a_AGDLP]] · [[04c_Ucty_a_pripojeni_PC]]
