---
aliases: [Spanning Tree Algorithm, algoritmus spanning tree]
tags: [slovnik]
---

# STA

**Spanning Tree Algorithm** – algoritmus, podle kterého [[STP protokol|STP]] vytvoří topologii bez smyček: zvolí jeden [[root bridge]] a každý switch k němu nechá jen jednu nejlevnější cestu. Např. v síti S1–S8 s několika kruhy se zablokují porty, až zbude strom.

---

## Podrobně

### Kroky

1. výběr **[[root bridge]]**,
2. každý switch zvolí **jednu nejlevnější cestu** k root bridge,
3. **redundantní cesty se zablokují** (data jimi neodcházejí ani nepřicházejí),
4. vznikne **topologie bez smyček** – od každého switche vede k rootu jen jedna cesta,
5. zablokované cesty v topologii fyzicky zůstávají; při poruše kabelu, switche nebo připojení nového zařízení se **algoritmus spustí znovu** a záložní cesta se aktivuje.

### Cena cesty

Nejlevnější cesta = nejnižší součet cen linek k root bridge. Rychlejší linka = nižší cena.

### Proč "spanning tree"

Výsledek je **strom** (graf bez kruhů), který „pokrývá" (spans) všechny switche.

**Souvisí:** [[STP protokol]], [[root bridge]], [[smyčka vrstvy 2]], [[redundance]], [[STP_Concepts_cast_1]]
