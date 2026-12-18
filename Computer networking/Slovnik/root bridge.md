---
aliases: [kořenový most, kořenový switch, root switch]
tags: [slovnik]
---

# root bridge

**Root bridge (kořenový most)** – [[switch]], který [[STP protokol|STP]] zvolí jako střed stromu. Všechny ostatní switche hledají nejlevnější cestu právě k němu. Např. ze switchů S1–S8 se root bridge stane ten s nejnižším Bridge ID.

---

## Podrobně

### Bridge = switch

Název je z doby mostů (bridge); v STP se switchi pořád říká "bridge".

### Jak se volí

- každý switch má **Bridge ID (BID)** = priorita (výchozí **32768**) + číslo VLAN + [[MAC adresa]],
- vyhraje **nejnižší BID**,
- při stejné prioritě rozhodne nejnižší MAC adresa.

### Co dělá

- je to první krok [[STA]],
- všechny porty root bridge jsou aktivní (přeposílají),
- ostatní switche k němu volí jednu nejlevnější cestu, redundantní porty se zablokují.

### Ruční nastavení

Výchozí volba podle MAC často vybere nejstarší switch, proto se root nastavuje ručně:

```
S1(config)# spanning-tree vlan 1 root primary
S1(config)# spanning-tree vlan 1 priority 4096
```

Ověření: `show spanning-tree`.

**Souvisí:** [[STP protokol]], [[STA]], [[switch]], [[smyčka vrstvy 2]], [[STP_Concepts_cast_1]]
