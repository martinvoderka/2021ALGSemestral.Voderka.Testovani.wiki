# Testování dovedností
## Semestrální práce
2021ALGSemestral.Voderka.Testovani

***

## 1. Zadání práce
Vytvoření konzolové aplikace, určené k testování znalostí studentů. Program nahrává otázky a odpovědi testů z textových souborů. Aplikace bude porovnávat uživatelské odpovědi se správnými a studenta bude hodnotit na základě počtu správných odpovědí a také rychlosti vyplnění testu. Výsledky jednotlivých zkoušených se budou ukládat do binárního souboru pro snadný přístup k datům. Aplikace musí dovolovat opakované spuštění testů a zobrazení výsledků pomocí menu. 

***

## 2. Návrh řešení
### a) Funkční specifikace
+     1. Spuštění testu
+         1.1. Načítání otázek 
+         1.2. Porovnávání uživatelské odpovědi se správnou odpovědí
+         1.3. Ukládání výsledků uživatele
+     2. Načítání výsledků seřazených podle získaných bodů
+         2.1. Načtení výsledků ze souboru do listu
+         2.2. Srovnání jednotlivých výsledků podle bodů
+         2.3. Výpis do konzole
+     3. Načítání výsledků seřazených podle času
+         3.1. Načtení výsledků ze souboru do listu
+         3.2. Srovnání jednotlivých výsledků podle času
+         3.3. Výpis do konzole

### b) Class diagram
![classDiagram](https://user-images.githubusercontent.com/80447084/119663775-f7cd4800-be32-11eb-87a4-f66e6cbc7a5e.png)

### c) Vstupní a výstupní soubory
+    soubor s otázkami questions.txt
+        standartní textový soubor s otázkami, každá otázka je sepsaná na jednom řádku
+    soubor s odpověďmi
+        standartní textový soubor s odpověďmi, řádky odpovídají otázkám
+    soubor s výsledky results.dat
+        zapsány výsledky testů, X-krát za sebou
+        UTF(string) - jméno testovaného
+        4 byte - int, počet dosažených bodů
+        4 byte - int, čas vyplňování testu

## 3. Testovací sada

## 4. Externí knihovna javax.sound
Využíváme primárně knihovnu javax.sound.sampled.Clip. Ta slouží k přehrávání zvuku bez využití reálného času, takže se hodí pro přehrání krátkého zvuku, jako je to v této aplikaci. Nejprve musíme nastavit soubor s cestou jako je to například u textových souborů. Poté nastavíme soubor jako AudioInputStream, získáme o něm informace. Poté můžeme otevřít kanál a přehrát zvuk. Po přehrání stačí pouze uzavřít kanál (podobně jako soubor, ze kterého čteme). Zvuk tedy přehráváme v programu přímo, existují i metody, které spustí zvuk, ale už nekontrolují konec a program běží dál během přehrávání.
