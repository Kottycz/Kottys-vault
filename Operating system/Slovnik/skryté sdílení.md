---
aliases: [hidden share, sdílení s dolarem, $ share]
tags: [slovnik]
---

# skryté sdílení

**Hidden share** – sdílená složka s `$` na konci názvu se nezobrazí v seznamu sdílení na serveru. Např. `home$` není vidět na `\\SRV1-DC`, ale `\\SRV1-DC\home$` funguje.

---

## Podrobně

- **není to zabezpečení** – kdo zná cestu, připojí se; přístup hlídá [[NTFS]]
- smysl: uživatelé to nepotřebují vidět (H: a profil se připojí samy), méně zvědavců
- systémová skrytá sdílení: `C$`, `ADMIN$`, `IPC$`

**Souvisí:** [[NTFS]], [[kočovný profil]], [[04_Active_Directory]]
