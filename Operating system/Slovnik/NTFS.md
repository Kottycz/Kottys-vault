---
aliases: [New Technology File System, NTFS oprávnění]
tags: [slovnik]
---

# NTFS

**New Technology File System** – souborový systém Windows, který u každé složky a souboru drží [[ACL]] (kdo smí co). Např. v `C:\home\eva.student` má Full Control jen Eva, Tomáš dostane *Access denied*.

---

## Podrobně

- oprávnění na kartě **Security** (`icacls` v příkazové řádce)
- platí **vždy** – přes síť i přímo na serveru
- × **oprávnění sdílení** (karta Sharing) – platí jen přes síť; když se potkají, platí **přísnější**
- dědičnost: `(OI)` soubory, `(CI)` podsložky, `(IO)` jen pro obsah, ne pro samotnou složku
- zkratky `icacls`: `F` Full, `RX` čtení a spuštění, `AD` vytvořit složku, `RD` vypsat, `X` projít

**Souvisí:** [[ACL]], [[skryté sdílení]], [[kočovný profil]], [[04_Active_Directory]]
