Aplikace Autoškola
# 1) Úvod
Aplikace slouží ke správě žáků v autoškole, umožňuje přidávat nové žáky (uživatele), objednávat praktické jízdy, plánovat teoretické hodiny a zobrazovat informace o již zapsaných uživatelích včetně jejich naplánovaných hodin.

Aplikace je vytvořena v Android Studiu pomocí Kotlinu, používá Firebase Firestore pro ukládání dat a je rozdělená na několik fragmentů, mezi kterými se přepíná z hlavní aktivity.

# 2) Struktura projektu
bash
Zkopírovat
Upravit
`app/
 ┣ manifests/
 ┃ ┗ AndroidManifest.xml
 ┣ java/kotlin
 ┃ ┗ com.example.mycarschool2
 ┃   ┣ MainActivity.kt
 ┃   ┣ HomeFragment.kt
 ┃   ┣ ObjednatJizduFragment.kt
 ┃   ┣ TeoretickaHodinaFragment.kt
 ┃   ┣ PodatPrihlaskuFragment.kt
 ┃   ┗ ZobrazitUzivateleFragment.kt
 ┣ res/
 ┃ ┗ layout/
 ┃   ┣ activity_main.xml
 ┃   ┣ fragment_home.xml
 ┃   ┣ fragment_objednat_jizdu.xml
 ┃   ┣ fragment_teoreticka_hodina.xml
 ┃   ┣ fragment_podat_prihlasku.xml
 ┃   ┗ fragment_zobrazit_uzivatele.xml
 ┗ build.gradle`
Knihovny a technologie
Firebase Firestore pro ukládání a čtení dat (users, lessons).
ConstraintLayout a ScrollView pro návrh rozvržení.
Fragments pro přehledné oddělení obrazovek.
View Binding pro pohodlnější práci s prvky rozhraní.
# 3) Popis hlavních částí
## 3.1 MainActivity.kt
Obsahuje hlavní layout activity_main.xml s tlačítky:
Objednat jízdu (otevírá ObjednatJizduFragment)
Teoretická hodina (otevírá TeoretickaHodinaFragment)
Podat přihlášku (otevírá PodatPrihlaskuFragment)
Zobrazit uživatele (otevírá ZobrazitUzivateleFragment)
Při startu aplikace zobrazuje HomeFragment.
## 3.2 HomeFragment.kt
Jednoduchá úvodní obrazovka (layout fragment_home.xml), zobrazuje základní informace či uvítací text.
## 3.3 ObjednatJizduFragment.kt
Umožňuje objednat praktickou jízdu.
Kód (layout fragment_objednat_jizdu.xml):
Spinner pro výběr auta (např. „Škoda Fabia“, „Audi A3“).
Další Spinner pro výběr uživatele (načítá se z kolekce users ve Firestore). Ukládá se jen ID vybraného uživatele.
CalendarView pro volbu data.
TimePicker s časovým omezením (7:00–19:00).
Tlačítko „Potvrdit jízdu“ uloží záznam do kolekce lessons s typem "practical".
## 3.4 TeoretickaHodinaFragment.kt
Slouží pro plánování teoretických hodin.
Layout fragment_teoreticka_hodina.xml obsahuje:
DatePicker (dialog) vyvolaný tlačítkem – povoleno pouze úterý a čtvrtek.
TimePicker (16:00–17:30).
Spinner pro výběr uživatele (opět z users).
Tlačítko „Přihlásit se“ uloží záznam do lessons s typem "teoretic".
## 3.5 PodatPrihlaskuFragment.kt
Formulář pro přidání nového žáka (layout fragment_podat_prihlasku.xml).
EditText pro jméno, příjmení, datum narození.
Po kliknutí na „Odeslat“ se hledá nejvyšší uživatelské ID v kolekci users a vytvoří se nový záznam o uživateli s dalším ID.
## 3.6 ZobrazitUzivateleFragment.kt
Zobrazení existujících uživatelů a jejich hodin (layout fragment_zobrazit_uzivatele.xml):
Spinner s uživateli (jméno + příjmení).
Tlačítko „Načíst údaje“:
Zobrazí detail uživatele (jméno, příjmení, narození).
Najde všechna data v lessons pro daného uživatele a rozdělí je na teoretické a praktické.
# 4) Datové modely
User

kotlin
Zkopírovat
Upravit
data class User(
    val id: Int = 0,
    val name: String = "",
    val last_name: String = "",
    val birthdate: String = ""
)
Ukládá se v kolekci users.

Lesson

kotlin
Zkopírovat
Upravit
data class Lesson(
    val date: String = "",
    val type: String = "" // "practical" nebo "teoretic"
    // volitelně např. "car", "user" (ID uživatele)
)
Ukládá se do kolekce lessons. Pole user obsahuje ID uživatele (int).

# 5) Firestore kolekce
users
Uchovává dokumenty s klíči id, name, last_name, birthdate.
id je generované pořadové číslo.
lessons
Uchovává dokumenty s klíči user (odkaz na users.id), date, type (practical/teoretic), volitelně car.
# 6) Spuštění aplikace
Projekt otevřete v Android Studiu.
Zajistěte, že máte Firebase konfiguraci (google-services.json) a přidanou dependency pro Firestore.
Spusťte aplikaci (např. na emulátoru).
Na hlavní obrazovce uvidíte tlačítka:
Objednat jízdu → Zadáte data praktické jízdy
Teoretická hodina → Zadáte data teorie
Podat přihlášku → Přidáte nového uživatele
Zobrazit uživatele → Můžete si zobrazit údaje a naplánované hodiny
V kolekci users a lessons na Firestore se objeví odpovídající záznamy.