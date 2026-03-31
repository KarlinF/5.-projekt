# Power BI Projekt
## Vizualizace dostupnosti základních potravin v České republice

**Autor:** Karolina Fizkova  
**Nástroj:** Microsoft Power BI Desktop  
**Datové zdroje:** Primární a sekundární tabulka z SQL projektu

---

## Popis projektu

Tento report vizualizuje data o dostupnosti základních potravin v České republice za období **2006–2018**. Vychází z datových podkladů připravených v rámci SQL projektu a zobrazuje vývoj mezd, cen potravin a makroekonomických ukazatelů evropských států.

Report je rozdělen do **4 stránek**, mezi kterými lze přecházet pomocí navigačního panelu v dolní části každé stránky.

---

## Struktura reportu

### Stránka 1 – Vývoj mezd v ČR
Zobrazuje vývoj průměrných hrubých mezd v České republice podle odvětví v období 2006–2018.

**Vizuály:**
- Spojnicový graf vývoje mezd podle odvětví
- Karta s celkovou průměrnou mzdou (26 690 Kč za celé období)
- Průřez pro výběr časového období
- Průřez pro výběr odvětví

**Klíčové zjištění:** Mzdy ve většině odvětví rostly, s výjimkou krizových let 2009 a 2013.

---

### Stránka 2 – Vývoj cen potravin
Zobrazuje vývoj průměrných cen vybraných kategorií potravin v čase.

**Vizuály:**
- Spojnicový graf vývoje cen podle kategorie potraviny
- Průřez pro výběr kategorie potraviny

**Klíčové zjištění:** Většina potravin v sledovaném období zdražovala, nejpomaleji zdražoval cukr krystalový (průměrně -1.92 % ročně).

---

### Stránka 3 – Ceny potravin podle kategorií
Zobrazuje srovnání průměrných cen potravin napříč kategoriemi.

**Vizuály:**
- Pruhový graf průměrných cen podle kategorie
- Průřez pro výběr časového období

**Klíčové zjištění:** Nejdražší potravinou bylo hovězí maso (průměrně ~190 Kč/kg), nejlevnější pivo výčepní (~10 Kč/0.5l).

---

### Stránka 4 – Makroekonomika
Zobrazuje makroekonomické ukazatele evropských států za stejné období.

**Vizuály:**
- Mapový graf HDP evropských států (velikost bubliny = výše HDP)
- Tabulka s HDP, GINI koeficientem a populací podle státu a roku
- Průřez pro výběr roku

**Klíčové zjištění:** Největší ekonomiky Evropy jsou Německo, Francie a Itálie. Česká republika patří mezi středně velké ekonomiky.

---

## Datové zdroje

### Primární tabulka (`primary_tab`)
- **Obsah:** Průměrné mzdy podle odvětví a průměrné ceny potravin podle kategorie v ČR
- **Období:** 2006–2018
- **Zdroj:** `t_karolina_fizkova_project_SQL_primary_final`

### Sekundární tabulka (`secondary_tab`)
- **Obsah:** HDP, GINI koeficient a populace evropských států
- **Období:** 2006–2018
- **Zdroj:** `t_karolina_fizkova_project_SQL_secondary_final`

---

## Vytvořené výpočty

### Measure (míra)
**Průměrná mzda celkem** — průměrná hrubá mzda napříč všemi odvětvími a roky
```
Průměrná mzda celkem = AVERAGE(primary_tab[avg_wage])
```

### Kalkulovaný sloupec
**Počet jednotek za mzdu** — kolik jednotek dané potraviny lze koupit za průměrnou mzdu
```
Počet jednotek za mzdu = INT(primary_tab[avg_wage] / primary_tab[avg_price])
```

---

## Interaktivní prvky
- **Navigátor stránek** — dostupný na každé stránce v dolní části
- **Průřezy/slicery** — filtrování podle roku, odvětví a kategorie potravin
- **Křížové filtrování** — kliknutím na prvek v jednom vizuálu se automaticky filtrují ostatní vizuály na stránce
