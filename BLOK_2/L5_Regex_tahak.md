# Python – tahák na regulární výrazy (REGEX)

> **Lekce 5 | Regulární výrazy**
>
> Regex je vzor, podle kterého Python hledá text. Nemusíš vědět, co přesně hledáš. Stačí vědět, jak to má vypadat.

## 1. Jak začít

```python
import re
```

Modul `re` je součástí Pythonu, nic nemusíš instalovat.

Regulární výrazy zapisuj s `r` před uvozovkami (tzv. *raw string*). Python pak ponechá zpětná lomítka tak, jak jsou napsaná.

```python
r"\d+"  # jedna nebo více číslic za sebou
```

Například `\b` bez `r` Python chápe jako znak backspace, s `r` ho modul `re` správně zpracuje jako hranici slova.

```python
re.findall(r"\bspí\b", "Kočka spí")  # ['spí']
```

## 2. Funkce modulu re – co chci udělat?

| Funkce | Co dělá | Co vrací |
| --- | --- | --- |
| `re.search(vzor, text)` | Najde první výskyt kdekoliv | `Match` nebo `None` |
| `re.match(vzor, text)` | Hledá pouze od začátku textu | `Match` nebo `None` |
| `re.fullmatch(vzor, text)` | Kontroluje, zda odpovídá celý text | `Match` nebo `None` |
| `re.findall(vzor, text)` | Najde všechny výskyty | Seznam (u skupin se výstup liší) |
| `re.finditer(vzor, text)` | Najde všechny výskyty včetně pozic | Iterátor objektů `Match` |
| `re.sub(vzor, nahrada, text)` | Nahradí nalezený text | Nový řetězec |
| `re.split(vzor, text)` | Rozdělí text podle vzoru | Seznam |
| `re.compile(vzor)` | Připraví vzor pro opakované použití | Objekt vzoru |
| `re.escape(text)` | Ošetří speciální znaky pro doslovné hledání | Řetězec |

```python
text = "Agent 007 má 3 úkoly."

re.search(r"\d+", text).group()  # '007'
re.match(r"\d+", text)           # None (text nezačíná číslem)
re.fullmatch(r"\d+", text)       # None (celý text není číslo)
re.findall(r"\d+", text)         # ['007', '3']
re.sub(r"\d+", "X", text)        # 'Agent X má X úkoly.'
```

**Pozor:** u vyhledávacích funkcí zadáváme nejdřív vzor, potom text. U `sub()` je mezi nimi ještě náhrada.

### Jak získat nalezenou hodnotu a její pozici?

```python
text = "Agent 007"
m = re.search(r"\d+", text)

if m:
    print(m.group())  # 007
    print(m.start())  # 6
    print(m.end())    # 9 (index prvního znaku za nálezem)
    print(m.span())   # (6, 9)
else:
    print("Nic jsem nenašel.")
```

Nejdřív ověř, že se něco našlo. Pokud je `m` rovno `None`, volání `m.group()` způsobí chybu.

Všechny nálezy i s pozicemi:

```python
for m in re.finditer(r"\d+", "Agent 007 má 3 úkoly."):
    print(m.group(), m.start())
# 007 6
# 3 13
```

## 3. Znaky – CO hledám?

| Zápis | Význam | Co může najít |
| --- | --- | --- |
| `\d` | Jedna číslice | `5` |
| `\D` | Cokoliv kromě číslice | `A`, `!` |
| `\w` | Písmeno, číslice nebo podtržítko | `ř`, `A`, `5`, `_` |
| `\W` | Cokoliv kromě `\w` | `!`, `@`, mezera |
| `\s` | Bílý znak (mezera, tabulátor, nový řádek…) | mezera |
| `\S` | Cokoliv kromě bílých znaků | `A`, `5` |
| `.` | Jeden libovolný znak kromě nového řádku | `a`, `7`, `!` |
| `\.` | Skutečná tečka | `.` |
| `[abc]` | Jeden z uvedených znaků | `a`, `b`, `c` |
| `[a-z]` | Malé anglické písmeno | `k` |
| `[A-Z]` | Velké anglické písmeno | `K` |
| `[A-Za-z]` | Malé nebo velké anglické písmeno | `k`, `K` |
| `[0-9]` | Číslice od 0 do 9 | `7` |
| `[^0-9]` | Cokoliv kromě číslic 0 až 9 | `A` |
| `[.,;]` | Jeden z uvedených oddělovačů | `.`, `,`, `;` |

**Velké písmeno u zkratek `\D`, `\W`, `\S` znamená opak malého.**

### Pozor na tečku a češtinu

```python
re.findall(r"3.14", "3.14, 3514, 3-14")   # ['3.14', '3514', '3-14']
re.findall(r"3\.14", "3.14, 3514, 3-14")  # ['3.14']

re.findall(r"[a-z]+", "žluťoučký kůň")     # ['lu', 'ou', 'k', 'k']
re.findall(r"\w+", "žluťoučký kůň")        # ['žluťoučký', 'kůň']
```

Metaznaky mají speciální význam: `. ^ $ * + ? { } [ ] \ | ( )`.
Pokud je chceš hledat doslovně, použij zpětné lomítko nebo `re.escape()`.

```python
cena = "(99.90 Kč)"
re.findall(re.escape(cena), "Cena je (99.90 Kč).")  # ['(99.90 Kč)']
```

## 4. Kvantifikátory – KOLIKRÁT?

| Zápis | Význam | Příklad |
| --- | --- | --- |
| `*` | Nula nebo vícekrát | `\d*` |
| `+` | Jednou nebo vícekrát | `\d+` |
| `?` | Nula nebo jednou (nepovinné) | `\d?` |
| `{3}` | Přesně třikrát | `\d{3}` |
| `{2,4}` | Dvakrát až čtyřikrát | `\d{2,4}` |
| `{2,}` | Minimálně dvakrát | `\d{2,}` |

Kvantifikátor patří pouze k předchozímu znaku nebo skupině.

```python
r"ahoj+"    # ahoj, ahojj, ahojjjj
r"(ahoj)+"  # ahoj, ahojahoj, ahojahojahoj
r"lesy?"    # les nebo lesy
```

### Hladový vs. líný kvantifikátor

Hladový (`*`, `+`) se snaží najít co nejvíce textu. Líný (`*?`, `+?`) co nejméně.

```python
html = "<b>tučně</b> a <b>ještě</b>"

re.findall(r"<b>.*</b>", html)   # ['<b>tučně</b> a <b>ještě</b>']
re.findall(r"<b>.*?</b>", html)  # ['<b>tučně</b>', '<b>ještě</b>']
```

## 5. Kotvy – KDE?

Kotvy samy o sobě nehledají žádný znak, pouze určují pozici.

| Zápis | Význam |
| --- | --- |
| `^` | Začátek textu |
| `$` | Konec textu (nebo před závěrečným novým řádkem) |
| `\b` | Hranice slova |

```python
text = "les, lesník, prales"

re.findall(r"les", text)       # ['les', 'les', 'les']
re.findall(r"\bles\b", text)   # ['les']
re.findall(r"\bles\w*", text)  # ['les', 'lesník']
```

```python
text = "rok 2026, PIN 12, kód 98765"
re.findall(r"\d{4}", text)       # ['2026', '9876']
re.findall(r"\b\d{4}\b", text)   # ['2026']
```

## 6. Skupiny a alternativy

| Zápis | Význam |
| --- | --- |
| `(...)` | Seskupí a zachytí část nálezu |
| `(?:...)` | Seskupí, ale nezachytí část samostatně |
| <code>&#124;</code> | NEBO |
| `(?P<nazev>...)` | Pojmenovaná skupina |

```python
re.findall(r"pes|kočka", "Venku je pes a kočka.")
# ['pes', 'kočka']

re.findall(r"(?:pan|paní) \w+", "pan Novák a paní Dvořáková")
# ['pan Novák', 'paní Dvořáková']
```

### Rozebrání data na části

```python
m = re.search(r"(\d{1,2})\. ?(\d{1,2})\. ?(\d{4})", "Narozen 7. 4.2009 v Praze")
if m:
    print(m.group())   # 7. 4.2009
    print(m.group(1))  # 7
    print(m.group(2))  # 4
    print(m.group(3))  # 2009
    print(m.groups())  # ('7', '4', '2009')
```

Pojmenovaná skupina:

```python
m = re.search(r"(?P<hod>\d{1,2}):(?P<min>\d{2})", "Sraz ve 14:30")
if m:
    print(m.group("min"))  # 30
```

**Pozor:** `findall()` s jednou zachycující skupinou vrací obsah skupiny, s více skupinami seznam n-tic. Pro pouhé seskupení použij `(?:...)`.

## 7. Příznaky (flags)

| Příznak | Zkratka | Význam |
| --- | --- | --- |
| `re.IGNORECASE` | `re.I` | Nerozlišuje malá a velká písmena |
| `re.MULTILINE` | `re.M` | `^` a `$` fungují pro každý řádek |
| `re.VERBOSE` | `re.X` | Umožňuje přehlednější zápis vzoru a komentáře |

```python
re.findall(r"agent", "Agent, agent, AGENT", re.I)
# ['Agent', 'agent', 'AGENT']

hlaseni = "Agent 007\nCentrála: rozumím\nAgent 042"
re.findall(r"^Agent \d+", hlaseni, re.M)
# ['Agent 007', 'Agent 042']
```

Více příznaků spojíš pomocí `re.I | re.M`.

## 8. re.compile() – vzor na jednom místě

Hodí se, pokud stejný vzor používáš opakovaně, třeba v cyklu.

```python
KOD_AGENTA = re.compile(r"AG-\d{3}")

for kod in ["AG-007", "AG-42", "ag-123", "AG-1234"]:
    print(kod, bool(KOD_AGENTA.fullmatch(kod)))
```

```text
AG-007 True
AG-42 False
ag-123 False
AG-1234 False
```

## 9. Vzory do praxe

| Co hledám | Vzor |
| --- | --- |
| Čísla | `r"\d+"` |
| Jednotlivé číslice | `r"\d"` |
| Slova včetně diakritiky (i číslice a podtržítka) | `r"\w+"` |
| České PSČ s mezerou | `r"\d{3} \d{2}"` |
| Samostatné čtyřmístné číslo | `r"\b\d{4}\b"` |
| Čas ve formátu 14:30 | `r"\d{1,2}:\d{2}"` |
| Datum ve formátu 7.4.2009 nebo 7. 4. 2009 | `r"\d{1,2}\. ?\d{1,2}\. ?\d{4}"` |
| České telefonní číslo | `r"(?:\+420 ?)?\d{3} ?\d{3} ?\d{3}"` |
| E-mailová adresa | `r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+"` |
| Nadbytečné bílé znaky | `r"\s+"` |
| Čárka nebo středník | `r"[,;]"` |

> Vzory pro datum, čas, telefon a e-mail kontrolují základní formát, nikoliv skutečnou platnost údaje. Pro kontrolu celého vstupu použij `fullmatch()`.

### Jak si sestavit vzor? Příklad PSČ

| Část | Význam |
| --- | --- |
| `\d{3}` | Přesně tři číslice |
| mezera | Jedna obyčejná mezera |
| `\d{2}` | Přesně dvě číslice |

```python
bool(re.fullmatch(r"\d{3} \d{2}", "251 64"))  # True
bool(re.fullmatch(r"\d{3} \d{2}", "25164"))   # False
```

### Čištění textu

```python
text = "  Tohle    je   \t text  s\nmezerami.  "
re.sub(r"\s+", " ", text).strip()
# 'Tohle je text s mezerami.'
```

### Rozdělení podle různých oddělovačů

```python
text = "jablka, hrušky;švestky;   třešně"
re.split(r"[,;]\s*", text)
# ['jablka', 'hrušky', 'švestky', 'třešně']
```

## 10. Mini cvičení

Nejdřív zkus odpovědět bez řešení.

1. Najdi všechna čísla v textu `"Na skladě je 12 jablek, 7 hrušek a 105 švestek."`.
2. Ověř, že kód agenta `"007"` obsahuje přesně tři číslice.
3. Najdi pouze skutečné `3.14` v textu `"Pí je 3.14, ne 3514 ani 3-14."`.
4. Najdi pouze samostatné slovo `les` v textu `"les, lesník, prales"`.
5. Najdi první číslo v textu `"Dnes žádná objednávka nepřišla."`. Pokud nic nenajdeš, vypiš `Žádné číslo.`. Program nesmí spadnout.

<details>
<summary>Zobrazit řešení</summary>

```python
import re

# 1
print(re.findall(r"\d+", "Na skladě je 12 jablek, 7 hrušek a 105 švestek."))
# ['12', '7', '105']

# 2
print(bool(re.fullmatch(r"\d{3}", "007")))  # True

# 3
print(re.findall(r"3\.14", "Pí je 3.14, ne 3514 ani 3-14."))  # ['3.14']

# 4
print(re.findall(r"\bles\b", "les, lesník, prales"))  # ['les']

# 5
m = re.search(r"\d+", "Dnes žádná objednávka nepřišla.")
if m:
    print(m.group())
else:
    print("Žádné číslo.")
```

</details>

---

## Co si hlavně zapamatovat

| Otázka | Odpověď |
| --- | --- |
| **CO** hledám? | `\d`, `\w`, `\s`, `[a-z]` |
| **KOLIKRÁT**? | `+`, `*`, `?`, `{3}` |
| **KDE**? | `^`, `$`, `\b` |
| První výskyt? | `search()` |
| Všechny výskyty? | `findall()` |
| Celý text odpovídá vzoru? | `fullmatch()` |
| Něco nahradit? | `sub()` |
| Text rozdělit? | `split()` |

**Regulární výrazy se nemusíš učit nazpaměť. Důležité je vědět, jak jednotlivé znaky kombinovat. Od zbytku máš tahák.**
