---
aliases: [try-catch, try catch, výjimka, vyjimka, exception]
tags: [slovnik]
---

# try-catch

**Zachycení chyby (výjimky) – kód v `try` se zkusí, a když spadne, místo pádu programu se provede `catch`.**

```csharp
try
{
    int a = int.Parse(Console.ReadLine());
}
catch
{
    Console.WriteLine("To není číslo");
}
```

---

## Podrobně

### Výjimka

**Výjimka** (exception) je chyba za běhu programu. Když ji nikdo nezachytí, program spadne. Časté výjimky:

| Výjimka | Kdy nastane |
| :-- | :-- |
| `FormatException` | `int.Parse("ahoj")` – text není číslo |
| `OverflowException` | číslo je moc velké pro [[int]] |
| `DivideByZeroException` | celočíselné dělení nulou |
| `IndexOutOfRangeException` | [[index]] mimo [[pole]] |

### Zápis

```csharp
try
{
    // kód, který může spadnout
}
catch (FormatException)
{
    // jen chyba formátu
}
catch (Exception e)
{
    // jakákoli jiná chyba, text chyby je v e.Message
    Console.WriteLine(e.Message);
}
```

- `catch` bez závorky zachytí **všechno**
- `catch (TypVýjimky)` zachytí jen tenhle typ
- víc `catch` za sebou – zkouší se odshora, provede se **první, který sedí**

### Jak to běží

1. provádí se `try` řádek po řádku
2. když nastane chyba, **zbytek `try` se přeskočí** a skočí se do `catch`
3. když chyba nenastane, `catch` se přeskočí úplně

### Kontrola vstupu

Na čísla z klávesnice je lepší [[parse|TryParse]] – je kratší a nepotřebuje výjimku. Oba způsoby jsou v [[06_Kontrola_vstupu]].

**Souvisí:** [[parse]], [[06_Kontrola_vstupu]], [[readline]], [[do_while]]
