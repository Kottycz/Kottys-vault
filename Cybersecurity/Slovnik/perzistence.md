---
aliases: [persistence, trvalý přístup]
tags: [slovnik]
---

# perzistence

Schopnost útočníka **udržet si přístup** do systému i po restartu, změně hesla nebo opravě chyby.

*Příklad: Malware se zapíše do Registry Run Keys a spustí se při každém přihlášení.*

---

## Podrobně

- fáze **Installation** v [[Cyber Kill Chain]]
- techniky: [[web shell]], [[backdoor]] ([[Meterpreter]]), Windows služba (T1543.003), Registry Run Keys / složka Po spuštění
- skrývání: [[timestomping]], název služby podobný systémové

**Souvisí:** [[backdoor]], [[MITRE ATT&CK]]
