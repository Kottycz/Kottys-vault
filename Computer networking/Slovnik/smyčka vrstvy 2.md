---
aliases: [smyčka 2. vrstvy, smyčky vrstvy 2, L2 smyčka, Layer 2 loop, switching loop]
tags: [slovnik]
---

# smyčka vrstvy 2

**Smyčka vrstvy 2** – stav, kdy mezi [[switch|switchi]] existuje víc aktivních cest a rámce v nich obíhají pořád dokola. Např. S1, S2, S3 propojené do trojúhelníku bez [[STP protokol|STP]] → jeden [[broadcast]] koluje sítí donekonečna.

---

## Podrobně

### Jak vznikne

- kvůli [[redundance|redundanci]] se switche propojí víc cestami (kruh, trojúhelník),
- switch posílá broadcast a [[neznámý unicast]] na **všechny porty kromě příchozího**,
- rámec se tak vrátí zpět jinou cestou a pošle se znovu → koluje pořád.

### Proč se sám nezastaví

[[Ethernet]] rámec nemá žádné pole jako [[TTL]] u [[IPv4]] (Hop Limit u [[IPv6]]), takže ho po určitém počtu skoků nic nezahodí.

### Následky

- **[[broadcast storm]]** – síť se zahltí broadcasty,
- **nestabilní [[CAM]] tabulka** – stejná [[MAC adresa]] se switchi střídavě objevuje na různých portech,
- **duplicitní rámce** – koncové zařízení dostane stejný rámec víckrát,
- vytížení CPU switchů, síť přestane fungovat.

### Řešení

[[STP protokol]] – pomocí [[STA]] zablokuje redundantní porty, takže zůstane jen jedna cesta. Na switchích Cisco je zapnutý defaultně.

**Souvisí:** [[STP protokol]], [[STA]], [[broadcast storm]], [[redundance]], [[switch]], [[STP_Concepts_cast_1]]
