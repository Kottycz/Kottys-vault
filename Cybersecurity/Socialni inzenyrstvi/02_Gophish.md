# Gophish

TryHackMe: **FGP-Gophish**. Jak provést **e-mailovou [[phishing]] kampaň** nástrojem **[[Gophish]]**. Jen pro vzdělávací účely.

## Nástroj Gophish

- **[[Gophish]]** – open-source nástroj na simulaci **phishingových kampaní**
- automaticky rozesílá e-maily s odkazem na **falešnou stránku** (napsanou ručně nebo naklonovanou)
- zvládne i velké firmy (tisíce zaměstnanců)
- cíl: najít slabá místa v **bezpečnostním povědomí** zaměstnanců a cíleně je školit
- ovládá se přes jednoduché **webové rozhraní**

## Postup kampaně (firma CoolCompany)

Scénář: jsi bezpečnostní administrátor, máš otestovat firmu phishingem.

Dostupné služby ve VM:

| Adresa | Co to je |
| :-- | :-- |
| `gophish.site` | ovládací panel Gophish |
| `email.site` | e-mailový klient/server (vidí všechny doručené e-maily) |
| `coolcompany.site` | skutečná stránka firmy (tu klonujeme) |
| `cool-company.site` | falešná doména mířící na Gophish (podobná skutečné) |

1. **Přihlášení** do `gophish.site` – `admin` / `Pa55w.rd`
2. **Sending Profile** – nastavení odesílání:
   - odesílatel: `admin@cool-company.site` (podobný skutečné firmě)
   - host: `smtp.email.site`, bez hesla (SMTP bez zabezpečení)
   - **Send Test Email** → ověřit v `email.site`
3. **Landing Page** – falešná kopie stránky:
   - **Import Site** z `http://coolcompany.site`
   - zapnout **zachytávání přihlašovacích údajů** a **Redirect to** na skutečnou stránku (po zadání se oběť přesměruje, aby si nevšimla)
4. **Email Template** – podoba e-mailu:
   - proměnné: `{{.FirstName}}`, `{{.LastName}}`, odkaz `{{.URL}}`
   - jako viditelný text odkazu dát skutečnou stránku, ale cíl vede na falešnou
5. **Users & Groups** – seznam obětí (aspoň 5), e-maily končí `@coolcompany.site`
6. **Campaign** – spojí vše dohromady, URL falešné domény `http://cool-company.site`, vybrat skupinu → **Launch Campaign**
7. **Nachytání** – v `email.site` otevřít e-mail, kliknout odkaz, zadat údaje (přesměruje na skutečnou doménu)
8. **Výsledky** – Dashboard → kampaň → statistiky (kdo otevřel e-mail, kdo poslal údaje), rozkliknout oběť → vidět zadané údaje
   - **Replay Credentials** – Gophish se zkusí s ukradenými údaji sám přihlásit na zadanou URL (`coolcompany.site/auth`)

## SET vs. Gophish

| | [[SET]] | [[Gophish]] |
| :-- | :-- | :-- |
| ovládání | terminál (menu) | webové rozhraní |
| hlavní použití | falešná stránka, [[payload]], přístup k PC | **hromadná e-mailová** kampaň |
| rozesílání e-mailů | ne (jen stránka/payload) | ano, automaticky celé skupině |
| měření úspěšnosti | ne | ano (dashboard, statistiky) |

## Otázky z místnosti

*(nevyplněno – doplním sám)*

| Úkol | Otázka |
| :-- | :-- |
| 1 | Co útočník zfalšuje? |
| 2 | Jak se jmenuje program na realizaci kampaně? |
| 3 | Jaký je tajný kód? |

## Související

- [[01_SET_Social_Engineering_Toolkit]], [[01_Cyber_Kill_Chain]]
- [[phishing]], [[spearphishing]]
