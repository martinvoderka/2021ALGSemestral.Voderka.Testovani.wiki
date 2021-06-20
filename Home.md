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
![SemestralClassDiag](https://user-images.githubusercontent.com/80447084/122689972-a2643b00-d226-11eb-8308-073bd21128db.png)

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

***

## 3. Testovací sada
Byl vytvořen soubor questions.txt s 20 otázkami a v souboru answers.txt byly vytvořeny správné odpovědi na otázky. Test byl několikrát vyplněn a odpovědi uloženy. Zde se nachází ukázkový chod programu (vyplnění testu, uložení výsledků a vypsání obou variant výsledků): 

`---------------------------------------------`  
`|  1    -           Start TEST              |`  
`|  2    -     Show results due points       |`  
`|  3    -       Show results due time       |`  
`|  4    -               End                 |`  
`---------------------------------------------`  
`1`  
`Enter you name: Lukas`  
  
`Odpovidej jednim slovem: `  
  
`1. Jak se nazyva clovek zapaleny do oblasti informacnich technologii? `  
`geek`  
`2. Jak zni krestni jmeno zakladatele spolecnosti Apple? `  
`steve`  
`3. Jaka firma vytvorila Deep Blue, pocitac, ktery porazil Garryho Kasparova v sachovem turnaji? `  
`ibm`  
`4. Jaka byla zkratka pro prvni Ceskoslovensky pocitac vyrobeny v roce 1958? `  
`sapo`  
`5. Jak se nazyvala panika ohledne pocitacu pred novym rokem 2000? `  
`y2k`  
`6. Ktery bezztratovy graficky format byl v roce 1989 vyvinut pro obrazky a kratke animace? `  
`gif`  
`7. Jaky programovaci jazyk se vyuziva pro technicke dokumenty? `  
`latex`  
`8. Jak se nazyva technologie pro telefonovani skrz internet? `  
`voip`  
`9. Jaky jazyk se pouziva pro pocitacove databaze? `  
`sql`  
`10. Kolik bitu je 1 byte? (vyjadri cislem) `  
`8`  
`11. Co za zvíře je Tux, maskot operačního systému linux? `  
`tucnak`  
`12. Jak se nazyva sit pro komunikaci uvnitr organizace/firmy? `  
`intranet`  
`13. Na jake soucastce byly postaveny pocitace druhe generace? `  
`tranzistor`  
`14. Jaka technologie je pojmenovana podle krale Norska a Danska, Harala Modrozuba? `  
`wifi`  
`15. Ktera pocitacova periferie byla vynalezena v roce 1964? `  
`klavesnice`  
`16. Jaka pocitacova komponenta se nazyva zkratkou CPU? `  
`procesor`  
`17. Jaky ciselny system pouziva pocitac? `  
`binarni`  
`18. Jaka zkratka se vyuziva pro oznaceni operacni pameti v pocitaci? `  
`ram`  
`19. Jakou klavesu vyuzijeme v programech pro krok zpet? Ctrl+___ `  
`v`  
`20. Fyzicke casti pocitace nazyvame jednim slovem: `  
`pc`  
`Your result: `  
`Lukas - 16/20 points, 126 seconds `  
`Do you want to save your score?`  
`yes`  
`---------------------------------------------`  
`|  1    -           Start TEST              |`  
`|  2    -     Show results due points       |`  
`|  3    -       Show results due time       |`  
`|  4    -               End                 |`  
`---------------------------------------------`  
`2`  
  
`Test results by points: `  
  
`martin - 20 points, 23 sec`  
`Lucka - 17 points, 139 sec`  
`Lukas - 16 points, 126 sec`  
`Viktor - 11 points, 86 sec`  
`Milos - 7 points, 59 sec`  
`Petr - 0 points, 11 sec`  
  
`---------------------------------------------`  
`|  1    -           Start TEST              |`  
`|  2    -     Show results due points       |`  
`|  3    -       Show results due time       |`  
`|  4    -               End                 |`  
`---------------------------------------------`  
`3`  
  
`Test results by time: `  
  
`Petr - 0 points, 11 sec`  
`martin - 20 points, 23 sec`  
`Milos - 7 points, 59 sec`  
`Viktor - 11 points, 86 sec`  
`Lukas - 16 points, 126 sec`  
`Lucka - 17 points, 139 sec`  
  
`---------------------------------------------`  
`|  1    -           Start TEST              |`  
`|  2    -     Show results due points       |`  
`|  3    -       Show results due time       |`  
`|  4    -               End                 |`  
`---------------------------------------------`  
`4`  
`Bye!`  
  
***

## 4. Externí knihovna javax.sound
Využíváme primárně knihovnu javax.sound.sampled.Clip. Ta slouží k přehrávání zvuku bez využití reálného času, takže se hodí pro přehrání krátkého zvuku, jako je to v této aplikaci. Nejprve musíme nastavit soubor s cestou jako je to například u textových souborů. Poté nastavíme soubor jako AudioInputStream, získáme o něm informace. Poté můžeme otevřít kanál a přehrát zvuk. Po přehrání stačí pouze uzavřít kanál (podobně jako soubor, ze kterého čteme). Zvuk tedy přehráváme v programu přímo, existují i metody, které spustí zvuk, ale už nekontrolují konec a program běží dál během přehrávání.
