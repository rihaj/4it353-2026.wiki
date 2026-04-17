První semestrální práce je projekt implementující síťovou hru minimálně pro dva hráče. Typickou volbou je nějaká jednoduchá tahová hra _(např. piškvorky, pexeso, lodě, člověče nezlob se, domino, různé karetní hry apod.)_. Je možné ale zvolit i složitější hry _(např. dáma, šachy nebo go)_, případně nějakou hru probíhající v reálném čase _(obvykle se jedná o různé variace na pong nebo arkádové střílečky typu asteroids nebo space invaders)_. Při dodržení níže uvedených podmínek ale můžete zvolit v zásadě libovolnou hru.

Práce se typicky zpracovává ve dvoučlenných týmech _(jeden ze studentů obvykle vyvíjí klienta, druhý server)_. Pokud máte k týmovým pracím extrémní odpor, můžete práci vypracovat i individuálně, byť toto rozhodně nedoporučuji _(stručně řečeno, je to dvojnásobek práce, odpovědnost za veškeré chyby nesete sami a získat můžete stejné penzum bodů jako student pracující v týmu)_. Práci je možné vypracovat i ve tříčlenném týmu, v případě zájmu o tuto variantu **je nutné se předem dohodnout s vyučujícím** na podmínkách _(je nutné implementovat dostatečně složitou hru a některá rozšíření typu lobby, chat apod.)_.

# Základní podmínky
 - Hra je založená na architektuře klient-server, hráči hrají prostřednictvím klientů připojených k serveru, který zprostředkovává jejich komunikaci a řídí průběh her.
 - Hra je minimálně pro dva hráče, kteří hrají proti sobě _(např. piškvorky)_. Hráčů ale může být i větší počet _(např. prší nebo žolíky)_.
 - K serveru se může připojit větší počet klientů. Pokud jsou hrou např. piškvorky, k serveru může být najednou připojeno např. 11 klientů, z toho bude 10 hráčů hrát _(5 současně probíhajících her pro 2 hráče)_ a 1 hráč bude čekat na připojení dalšího klienta _(protihráče)_.
 - Server bude nějakým způsobem párovat hráče pro hru. Hra může začít automaticky po připojení dostatečného počtu klientů. Nebo je možné implementovat nějakou formu lobby _(např. hráč se připojí a může ke hře vyzvat jiného hráče, ten může výzvu přijmout, nebo odmítnout apod.)_.
 - Hráč si v klientovi před připojením k serveru zvolí své uživatelské jméno, které musí být jedinečné. Server umí vyřešit situaci, kdy se připojí hráč s uživatelským jménem, které je již obsazené.
 - Klient má grafické uživatelské rozhraní _(implementované např. pomocí JavaFX, Swingu nebo podobného frameworku)_.
 - Klient i server používají některý z běžných logovacích frameworků _(např. Logback nebo Log4J 2)_ a logují svůj provoz do souboru.
 - Klient i server umožňují nastavit adresu a port pro síťovou komunikaci _(např. pomocí GUI nebo konfiguračního souboru)_. Jinými slovy adresa a port nebudou přímo ve zdrojovém kódu aplikací.
 - Klient i server umí adekvátně vyřešit situaci, kdy se rozpadne síťové spojení.
 - Klient a server vzájemně komunikují prostřednictvím textového protokolu s kódováním UTF-8, nebo prostřednictvím serializace objektů _(lze využít nativní serializaci v Javě, nebo knihovny pro serializaci objektů do formátů typu JSON, XML, YAML, Protobuf apod.)_.
 - Komunikace mezi klientem a serverem probíhá obousměrně a nezávisle _(klient na server odesílá data informující o aktuálním tahu hráče, server klientovi odesílá data informující o tazích druhého hráče a případně dalších změnách stavu hry)_. Jinými slovy komunikaci není možné založit na principu request-response _(na kterém je postavený např. protokol HTTP)_, protože klient by se musel neustále aktivně ptát serveru, jestli se stav hry nějak nezměnil.

# Co je třeba odevzdat

## Zadání práce _(do **26. 4. 2026**)_
Mělo by se jednat o dokument ve formátu PDF nebo MD obsahující:
 - Výběr konkrétní hry a popis pravidel _(ideálně takový, aby o správném postupu ve hře nemohla být žádná pochybnost)_. Tento bod nepodceňte především v případě, kdy budete implementovat méně obvyklou hru.
 - Základní návrh klientské aplikace _(stručný popis, jak bude aplikace fungovat, co všechno bude umožňovat a jak se bude ovládat)_, může být doplněný i grafickými návrhy obrazovek _(wireframy)_.
 - Specifikaci komunikačního protokolu _(na takové úrovni detailu, aby dle něj bylo možné implementovat nového klienta nebo nový server, kteří budou fungovat s odpovídajícím protějškem, který odevzdáte)_.
 - Rozdělení práce v týmu _(aby na obhajobě bylo jasné, kdo nese odpovědnost za konkrétní chyby :)_.

## Kompletní projekt _(ve zkouškovém období)_
Mělo by se jednat o archiv ve formátu ZIP nebo 7Z _(nebo nějaký jiný běžně používaný formát)_ obsahující:
 - Adresář se všemi zdrojovými kódy _(ideálně projekt sestavovaný pomocí nástrojů Maven nebo Gradle)_. Pokud v rámci týmu budete verzovat zdrojové kódy pomocí nástroje Git, je možné odevzdat adresář obsahující [bare repository](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---bare) s celou historií.
 - Adresář s připravenou aplikací klienta _(buď tzv. fat-JAR, nebo běžný spustitelný JAR archiv společně se všemi knihovnami, které aplikace potřebuje mít pro spuštění na classpath)_.
 - Adresář s připravenou aplikací serveru _(buď tzv. fat-JAR, nebo běžný spustitelný JAR archiv společně se všemi knihovnami, které aplikace potřebuje mít pro spuštění na classpath)_.
 - Základní uživatelskou dokumentaci obou aplikací ve formátu PDF nebo MD _(popis nastavení a ovládání klientské aplikace, popis konfiguračních parametrů serveru apod.)_. Je možné zde využít dokument se zadáním, zaktualizovat ho a doplnit potřebné informace.
 - README soubor ve formátu TXT nebo MD se základním popisem projektu, především:
   - Název hry
   - Jména členů týmu
   - Stručný návod na kompilaci, sestavení a spuštění celého projektu
   - Seznam známých chyb, které se vám nepodařilo vyřešit
   - Popis odchylek oproti původnímu zadání

# Požadavky na zdrojové kódy
Zdrojové kódy obou aplikací musí splňovat typické podmínky, které studenti znají z povinných kurzů zaměřených na vývoj aplikací v Javě:
 - V kódu budou dodržovány základní konvence a formátování, viz např. [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).
 - V kódu bude dokumentace ve formě javadocových komentářů. Měly by být stručně popsány všechny třídy a dále metody s netriviální logikou. V komentářích byste se měli zaměřit především na to, co nemusí být ze zdrojového kódu na první pohled patrné _(jak to celé funguje dohromady, jakou roli hrají jednotlivé třídy, proč jste se rozhodli určitý problém řešit právě takovýmto způsobem apod.)_.
 - Kód by měl být zkontrolovaný pomocí vhodného nástroje pro statickou analýzu kódu _(základní záložka 'Problems' v IntelliJ Idea, SonarQube, Checkstyle, PMD, FindBugs apod.)_ a neměly by v něm být zbytečné nálezy, které na obhajobě nedokážete vysvětlit.

V projektech nemusí být automatizované testy _(byť jsou samozřejmě vítané)_.