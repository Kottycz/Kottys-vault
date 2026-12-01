---
aliases: [Opakování 6, Kontrola vstupu, Ošetření vstupu]
tags: [opakovani, csharp]
---

# 06 – Kontrola vstupu

Opakování k testu. Navazuje na [[02_Vstup_vystup]] a [[parse|parsování]].

## Proč kontrolovat vstup

[[readline|Console.ReadLine()]] vrací vždycky **[[string|řetězec]]**. Když uživatel napíše místo čísla `ahoj`, `int.Parse()` **spadne** s chybou `FormatException` a program skončí.

```csharp
int cislo = int.Parse(Console.ReadLine());   // "ahoj" -> program spadne
```

Řešení jsou dvě:

| Způsob | Jak funguje |
| :-- | :-- |
| **TryParse** | zkusí převod, vrátí [[bool]] jestli se povedl – **nic nespadne** |
| **[[try_catch\|try-catch]]** | použije normální `Parse`, a když spadne, chybu **zachytí** |

## 1. TryParse

```csharp
bool povedlo = int.TryParse(text, out int cislo);
```

- vrátí `true` – převod se povedl, číslo je v `cislo`
- vrátí `false` – vstup není číslo, v `cislo` je `0`
- `out` – přes něj metoda vrací převedené číslo do proměnné

```csharp
if (int.TryParse(Console.ReadLine(), out int cislo))
{
    Console.WriteLine($"Zadal jsi {cislo}");
}
else
{
    Console.WriteLine("To není číslo");
}
```

### Opakování, dokud nezadá číslo

Spojení s [[while]] – cyklus běží, **dokud převod nevyjde** (`!` = negace, viz [[logicke_operatory]]):

```csharp
int cislo;
Console.Write("Zadej číslo: ");
while (!int.TryParse(Console.ReadLine(), out cislo))
{
    Console.Write("Neplatné číslo, zkus znovu: ");
}
```

## 2. try-catch

Podrobně: [[try_catch]].

```csharp
try
{
   kód, který může spadnout
}
catch
{
   co se stane, když spadne
}
```

- **try** – blok, kde se zkouší riskantní kód
- **catch** – provede se jen tehdy, když v `try` nastane **výjimka** (chyba)
- když chyba nenastane, `catch` se přeskočí

```csharp
try
{
    int cislo = int.Parse(Console.ReadLine());
    Console.WriteLine($"Zadal jsi {cislo}");
}
catch (FormatException)
{
    Console.WriteLine("To není číslo");
}
```

### Opakování, dokud nezadá číslo

Spojení s [[do_while|do while]] a [[bool|bool]] proměnnou jako příznakem:

```csharp
int cislo = 0;
bool ok = false;
do
{
    try
    {
        Console.Write("Zadej číslo: ");
        cislo = int.Parse(Console.ReadLine());
        ok = true;
    }
    catch
    {
        Console.WriteLine("Neplatné číslo, zkus znovu.");
    }
}
while (!ok);
```

## Který použít

| | TryParse | try-catch |
| :-- | :-- | :-- |
| Délka kódu | **kratší** | delší |
| Rychlost | rychlejší | pomalejší (výjimka je drahá) |
| Použití | **kontrola vstupu od uživatele** | obecné chyby (soubory, dělení nulou…) |

Na kontrolu čísel z klávesnice **používej TryParse**. `try-catch` je obecný nástroj na jakoukoli chybu, ne jen na převod.

**Souvisí:** [[01_Operatory_promenne]], [[02_Vstup_vystup]], [[03_Podminky]], [[04_Cykly]], [[05_Pole]]
