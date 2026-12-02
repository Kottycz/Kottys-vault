---
aliases: [reverzní shell, zpětný shell]
tags: [slovnik]
---

# reverse shell

Spojení, kdy se **napadený počítač sám připojí** k útočníkovi a dá mu přístup do příkazové řádky.

*Příklad: Po spuštění payloadu se oběť připojí na port 4545 útočníka a ten ovládá její CMD.*

---

## Podrobně

- obrací směr spojení, aby prošlo přes [[firewall]] (odchozí spojení se blokuje míň)
- útočník má předtím spuštěný **listener**
- v praxi často přes [[Meterpreter]]

**Souvisí:** [[payload]], [[Meterpreter]], [[backdoor]]
