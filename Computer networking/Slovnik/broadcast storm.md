---
aliases: [vysílací bouře, broadcastová bouře, broadcast storms]
tags: [slovnik]
---

# broadcast storm

**Broadcast storm (vysílací bouře)** – abnormálně vysoký počet [[broadcast|broadcastů]], který zahltí síť během určitého časového období. Typicky ji způsobí [[smyčka vrstvy 2]], např. [[ARP]] request začne obíhat mezi switchi pořád dokola.

---

## Podrobně

### Jak vznikne

- v síti je [[smyčka vrstvy 2|smyčka]] a neběží [[STP protokol|STP]],
- switch pošle broadcast všemi porty kromě příchozího,
- kopie se vracejí a každý switch je znovu rozesílá → počet broadcastů roste.

### Co způsobí

- spotřebuje celou [[šířka pásma|šířku pásma]],
- všechna zařízení v [[broadcast doména|broadcast doméně]] musí každý broadcast zpracovat → přetížené CPU,
- síť je během vteřin nepoužitelná.

### Prevence

- [[STP protokol]] – zabrání smyčkám,
- menší broadcast domény pomocí [[VLAN]].

**Souvisí:** [[broadcast]], [[smyčka vrstvy 2]], [[STP protokol]], [[broadcast doména]], [[STP_Concepts_cast_1]]
