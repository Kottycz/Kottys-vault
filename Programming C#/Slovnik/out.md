---
aliases: [out parametr, výstupní parametr]
tags: [slovnik]
---

# out

**Výstupní parametr – metoda do něj zapíše hodnotu a ta se dostane ven do tvé proměnné.** Nejčastěji u `TryParse`.

```csharp
int.TryParse("42", out int cislo);   // v cislo je teď 42
```

---

## Podrobně

### Proč existuje

Metoda může přes `return` vrátit jen **jednu** hodnotu. Když potřebuje vrátit víc, zbytek vrací přes `out`.

`TryParse` vrací:
- přes `return` → [[bool]], jestli se převod povedl
- přes `out` → samotné převedené číslo

### Dva zápisy

```csharp
// proměnná se deklaruje rovnou v závorce
int.TryParse(text, out int cislo);

// proměnná už existuje
int cislo;
int.TryParse(text, out cislo);
```

Druhý zápis je potřeba, když proměnnou chceš používat **za cyklem** nebo v jiném bloku – viz [[06_Kontrola_vstupu]].

### Pravidla

- `out` se píše **i při volání** metody, nejen v její definici
- proměnná **nemusí mít hodnotu** předem – metoda ji vždycky nastaví
- když převod nevyjde, `TryParse` tam dá `0`

### Rozdíl oproti ref

| | `out` | [[ref]] |
| :-- | :-- | :-- |
| Hodnota předem | **nemusí** být | **musí** být |
| Směr | jen ven z metody | dovnitř i ven |

**Souvisí:** [[parse]], [[ref]], [[06_Kontrola_vstupu]], [[bool]]
