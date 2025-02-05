**Úvod**
Tato aplikace uživatelům přináší vánoční atmosféru prostřednictvím:  

Zajímavostí o Vánocích – tradice, zvyky, historie, jídla.  
Krátkého vědomostního kvízu – 5 otázek typu multiple choice, vyhodnocení výsledku, možnost opakování.  
Cílem je zábavným způsobem rozšířit znalosti o vánočních tradicích a navodit sváteční náladu.  

# Funkce aplikace
**Hlavní obrazovka (MainActivity)**  
Vánoční pozadí, tlačítka pro:  
Zobrazení vánočních zajímavostí  
Spuštění kvízu  
**Obrazovka s vánočními zajímavostmi** (ZajimavostiActivity)  
Dlouhý text (cca 100 slov) popisující tradice.  
Tlačítko pro návrat na hlavní stránku.  
**Obrazovka Kvíz** (KvizActivity)  
5 otázek, každá se 3 možnostmi A, B, C.  
Tlačítka Zpět a Další pro pohyb mezi otázkami.  
Po kliknutí na odpověď se tlačítko rozsvítí zeleně (správně) nebo červeně (špatně).  
Aplikace si pamatuje, zda byla odpověď správná nebo ne.  
**Obrazovka Výsledku** (QuizResultActivity)  
Zobrazení počtu správných odpovědí z 5.  
Tlačítka Opakovat kvíz a Hlavní stránka.  
**Vánoční motiv**  
Pozadí s vánoční grafikou (vánoční stromečky, vločky atd.).  
Tlačítka v červené/zelené barvě, tučné písmo pro čitelnost.  
**Vlastní ikona**  
Nahrazen výchozí „ic_launcher“ ikonou za vánoční symbol.  
# Postup implementace  
## Nastavení projektu v Android Studiu  
Otevři Android Studio a vytvoř New Project → Empty Activity.  
Pojmenuj ho např. VanocniKviz.  
Zvol jazyk Kotlin (lze i Java, ale příklad je v Kotlinu).  
Po vytvoření se automaticky založí MainActivity a základní layout activity_main.xml.  
## Přidání dalších aktivit  
**ZajimavostiActivity:**  
Slouží pro dlouhý text o Vánocích.  
Layout: activity_zajimavosti.xml (ScrollView, TextView, button pro návrat).  
**KvizActivity:**  
Obsahuje 5 otázek, 3 odpovědi, tlačítka Zpět/Další.  
Layout: activity_kviz.xml.  
**QuizResultActivity:**  
Ukazuje skóre, tlačítka pro opakování kvízu a návrat na hlavní stránku.  
Layout: activity_quiz_result.xml.  
## Logika kvízu  
Seznam otázek: vytvoř data class Question s textem otázky, možnostmi A/B/C, správnou odpovědí.  
KvizActivity ukládá aktuální index otázky a pole odpovědí (boolean? = správně, špatně, nezodpovězeno).  
Kliknutím na odpověď vyhodnotí, zda je správná (rozsvítí zeleně) nebo špatná (rozsvítí červeně).  
Tlačítkem Další se posouvá na další otázku, Zpět o jednu zpět.  
Po poslední otázce zobrazuje QuizResultActivity (počet správných z 5).  
## Vlastní ikona  
Image Asset (v Android Studiu):  
Klik pravým na app → New → Image Asset.  
Zvol „Launcher Icons (Adaptive and Legacy)“.  
Nastav zdrojový obrázek (např. icon.png) a vygeneruj.  
Android Studio vytvoří ic_launcher ikony ve složce mipmap-... a upraví  AndroidManifest.xml.  
# Závěr  
Tato aplikace uživatelům přiblíží vánoční atmosféru a zábavnou formou prověří jejich znalosti vánočních tradic.