Druhá semestrální práce je projekt představující aplikaci s grafickým uživatelským rozhraním, která pracuje s relační databází. Typickou volbou je nějaká evidenční aplikace nebo rezervační systém. Je možné ale zvolit i něco složitějšího, případně práci s databází vhodně zakomponovat do semestrální práce č. 1.

Práce se typicky zpracovává individuálně, je ale možné ji vypracovat i v dvoučlenných týmech _(je nutné implementovat dodatečné podmínky navíc, viz níže)_.

# Základní podmínky
 - Perzistentní vrstva bude realizována pomocí frameworku pro objektově-relační mapování, který implementuje specifikaci JPA _(Java Persistence API)_, např. Hibernate, EclipseLink nebo DataNucleus.
 - Aplikace musí zahrnovat minimálně 3 entitní třídy, které se ukládají do perzistentní vrstvy _(tj. i v databázi musí být minimálně 3 tabulky)_.
 - Aplikace musí umožňovat záznamy těchto 3 entitních tříd číst, vytvářet, editovat i mazat. Jinými slovy nepostačuje vyrobit aplikaci, která reálně pracuje např. s jedinou tabulkou a zbylé dvě používá jen jako read-only číselníky.
 - Mezi entitními třídami musí být minimálně 1 vztah 1:n.
 - Aplikace musí využívat transakce.
 - Aplikace má grafické uživatelské rozhraní _(implementované např. pomocí JavaFX, Swingu nebo podobného frameworku)_.
 - Aplikace používá některý z běžných logovacích frameworků _(např. Logback nebo Log4J 2)_ a loguje svůj provoz do souboru.
 - Aplikace umožňuje nastavit adresu, port, název databáze, uživatelské jméno a heslo pro připojení k databázi _(např. pomocí konfiguračního souboru, do kterého se budou zadávat odděleně nebo ve formě kompletního connection stringu)_. Jinými slovy tyto údaje nebudou přímo ve zdrojovém kódu aplikace.
 - Aplikace nesmí dovolit porušení integrity dat. Je přitom nutné počítat s tím, že k databázi může přistupovat více uživatelů současně, např. aplikace bude souběžně spuštěná na 2 počítačích nebo bude za běhu aplikace připojený také administrátor provádějící datové úpravy přímo v databázi.
 - Aplikace umí adekvátně vyřešit situace, kdy nelze navázat nebo se rozpadne síťové spojení s databází _(např. se k databázi nelze připojit již při startu aplikace, databáze je při provedení některé operace nedostupná nebo má velmi dlouhou odezvu)_.

## Rozšířené podmínky pro dvoučlenný tým
 - Aplikace musí zahrnovat minimálně 6 entitních tříd.
 - Mezi entitními třídami musí být minimálně 1 vztah 1:n a dále minimálně 1 vztah m:n nebo dědičnost.

# Co je třeba odevzdat

## Zadání práce _(do **31. 5. 2026**)_
Mělo by se jednat o dokument ve formátu PDF nebo MD obsahující:
 - Základní návrh aplikace _(stručný popis, jak bude aplikace fungovat, co všechno bude umožňovat a jak se bude ovládat)_, může být doplněný i grafickými návrhy obrazovek _(wireframy)_.
 - Diagram entitních tříd _(tj. diagram tříd včetně jejich datových atributů a vazeb mezi třídami)_.
 - V případě dvoučlenného týmu rozdělení práce _(aby na obhajobě bylo jasné, kdo nese odpovědnost za konkrétní chyby :)_.

## Kompletní projekt _(ve zkouškovém období)_
Mělo by se jednat o archiv ve formátu ZIP nebo 7Z _(nebo nějaký jiný běžně používaný formát)_ obsahující:
 - Adresář se všemi zdrojovými kódy _(ideálně projekt sestavovaný pomocí nástrojů Maven nebo Gradle)_. Pokud při vývoji budete verzovat zdrojové kódy pomocí nástroje Git, je možné odevzdat adresář obsahující [bare repository](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---bare) s celou historií.
 - Adresář s připravenou aplikací _(buď tzv. fat-JAR, nebo běžný spustitelný JAR archiv společně se všemi knihovnami, které aplikace potřebuje mít pro spuštění na classpath)_.
 - SQL skript pro přípravu databáze _(založení tabulek a dalších objektů)_, který je třeba aplikovat před prvním spuštěním.
 - Základní uživatelskou dokumentaci aplikace ve formátu PDF nebo MD _(popis nastavení a ovládání aplikace, popis konfiguračních parametrů apod.)_. Je možné zde využít dokument se zadáním, zaktualizovat ho a doplnit potřebné informace.
 - README soubor ve formátu TXT nebo MD se základním popisem projektu, především:
   - Název aplikace
   - Jméno autora _(jména členů týmu)_
   - Stručný návod na kompilaci, sestavení a spuštění celého projektu
   - Název a verzi relační databáze, kterou aplikace podporuje
   - Seznam známých chyb, které se vám nepodařilo vyřešit
   - Popis odchylek oproti původnímu zadání

# Požadavky na zdrojové kódy
Zdrojové kódy aplikace musí splňovat typické podmínky, které studenti znají z povinných kurzů zaměřených na vývoj aplikací v Javě:
 - V kódu budou dodržovány základní konvence a formátování, viz např. [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).
 - V kódu bude dokumentace ve formě javadocových komentářů. Měly by být stručně popsány všechny třídy a dále metody s netriviální logikou. V komentářích byste se měli zaměřit především na to, co nemusí být ze zdrojového kódu na první pohled patrné _(jak to celé funguje dohromady, jakou roli hrají jednotlivé třídy, proč jste se rozhodli určitý problém řešit právě takovýmto způsobem apod.)_.
 - Kód by měl být zkontrolovaný pomocí vhodného nástroje pro statickou analýzu kódu _(základní záložka 'Problems' v IntelliJ Idea, SonarQube, Checkstyle, PMD, FindBugs apod.)_ a neměly by v něm být zbytečné nálezy, které na obhajobě nedokážete vysvětlit.

V projektu nemusí být automatizované testy _(byť jsou samozřejmě vítané)_.