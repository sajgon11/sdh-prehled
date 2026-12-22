# SDH Přehled

## Přístup
[Webová verze aplikace](https://sajgon11.github.io/sdh-prehled/sdh-prehled.html)

Pro použití offline je nutné stránku uložit přes CTRL+s nebo přes menu "Uložit stránku", "Uložit stránku jako" apod. Případně nainstaloval jako aplikaci.

## Instalace aplikace

### Instalace pro PC jako aplikace

1. Na počítači otevřete aplikaci v prohlížeči a stiskněte tlačítko instalace.

   ![Otevření nabídky Uložit stránku jako](images/install_pc_1.png)

2. Dokončete instalaci přes tlačítko **Další** a **Instalovat**.

### Instalace do telefonu jako aplikace

1. V telefonu otevřete stránku aplikace v prohlížeči podporujícím instalaci webových aplikací, například v Chrome pro Android.
2. Otevřete nabídku prohlížeče, klepněte na **Nainstalovat aplikaci** (případně **Nainstalovat a vytvořit zástupce**) a instalaci potvrďte.

   ![Nabídka instalace webové aplikace v telefonu](images/install_phone_1.png)

   ![Potvrzení instalace aplikace v telefonu](images/install_phone_2.png)

3. Spusťte aplikaci z nové ikony na ploše. Při prvním otevření stránky a instalaci buďte připojeni k internetu; poté lze aplikaci používat i offline.

## Popis
Aplikace ve formě webové stránky v jednom souboru pro vizualizaci dat z centrální evidence SH ČMS a kontrolu offline kopii evidence a kontrolu dostupnosti vyznamenání pro členy sboru SDH.

Obsahuje také přehled narozenin členů s vyhledáváním, řazením a nastavitelnými věkovými výročími.

Kliknutím na jméno v přehledech členů, vyznamenání nebo narozenin se otevře detail člena s udělenými, dostupnými, příští rok dostupnými a nedostupnými vyznamenáními včetně vyhodnocení jejich podmínek.

Obsahuje také všechny udělované vyznamenání zobrazené jako seznam nebo strom. U každého vyznamenání je jeho popis, kdo vyznamenání uděluje a podmínky pro označení automatického nároku na vyznamenání.
Strom vyznamenání je interaktivní přehled vyznamenání podle úrovně udělování. Obsahuje stejné detaily jako seznam jen je lépe znázorněna posloupnost vyznamenání

## Demo aplikace na telefonu
![Application preview](images/demo_phone.gif)

## Demo aplikace na pc
![Application preview](images/demo_pc.gif)

## Nápověda

Aplikace slouží k místnímu zobrazení a kontrole údajů z exportu centrální evidence SDH a k orientačnímu přehledu vyznamenání jednotlivých členů. Také umožňuje automatizovanou kontrolu předpokladů pro vyznamenání.

### K čemu je aplikace určena

- K místnímu načtení a přehlednému zobrazení údajů z exportu členů.
- K vyhledávání a prohlížení členských údajů, narozenin a zaznamenaných vyznamenání.
- K orientační kontrole předpokladů pro vyznamenání podle údajů, které jsou v exportu k dispozici.
- K práci s daty přímo v prohlížeči, včetně použití bez připojení k internetu.

### K čemu aplikace určena není

- Nenahrazuje oficiální evidenci členů ani její správu; importované údaje v původním exportu neupravuje.
- Nerozhoduje o udělení vyznamenání a její výpočty nejsou oficiálním potvrzením nároku.
- Neověřuje úplnost ani správnost zdrojových údajů; výsledek je nutné zkontrolovat. Při změně údajů v centrální evidenci SDH je třeba vygenerovat nový export a znovu ho importovat.
- Není zabezpečeným archivem ani zálohou osobních údajů.

### Jak začít

1. V položce **Import** vyberte soubor s exportem členů z centrální evidence SDH. Aplikace načte podporovaný soubor a zobrazí kontrolu importovaných údajů.
2. Pro přehled členů, vyznamenání a narozenin použijte položky menu. Seznam a strom vyznamenání jsou dostupné i bez importu.
3. Pro vyzkoušení funkcí můžete načíst ukázková data; jsou fiktivní.

### Jak vytvořit export členů

1. Přihlaste se do [centrální evidence SDH](https://www.evidencesdh.cz).
2. Otevřete požadovaný sbor SDH pro export.
3. Klikněte na **Export do MS Excel**.
4. Stáhne se exportovaný soubor.

### Výpočet nároků na vyznamenání
**Výpočty nároků na vyznamenání jsou orientační a nenahrazují kontrolu úplnosti evidence ani rozhodnutí příslušného orgánu.**

Aplikace hodnotí jen formální podmínky pro udělení vyznamenání. Nezohledňuje aktivitu členů ani jejich příspěvěk k fungování sboru.

Některé vyznamenání jako např. Medaile Za záchranu života, Medaile Za odvahu a statečnost, Medaile Za mezinárodní spolupráci atd. mají nastavenou ruční podmínku udělení, protože neexistuje způsob jak by aplikace automaticky mohla zkontrolovat nárok na dané vyznamenání. To znamená, že dané vyznamenání nebudou nikdy zobrazena jako vyznamenání na než má nějaký člen nárok.

U ocenění za věrnost se po zaznamenání vyššího ocenění nižší stupně již nezobrazují jako dostupný nárok, i když nebyly uděleny všechny předchozí stupně. Pokud má člen současně nárok na více stupňů ocenění za věrnost, včetně medaile za 10 let, mezi dostupnými oceněními se zobrazí pouze nejvyšší stupeň.

#### Podmínky vyznamenání rozdílné od oficiální dokumentace
Podmínky pro udělení jednotlivých vyznamenání jsou převzané z dokumentu: [Soubor předpisů SH ČMS - I/3 - 2013, STATUT ČESTNÝCH VYZNAMENÁNÍ A TITULŮ SH ČMS](https://www.dh.cz/images/Dokumenty/Vnitroorganizacni/statut-vyznamenani.pdf)

V aplikaci jsou některé podmínky upravené nebo změněné kvůli nemožnosti vyhodnocení podmínky a nebo zlepšení uživatelské zkušenosti

Seznam změn proti oficiální dokumentaci:

- Čestné uznání SDH
    - přidána podmínka 3 roky členem sboru, aby se vyznamenání nezobrazovalo i úplně novým členům
- Medaile Za zásluhy o výchovu
    - změna podmínky 10 let vedoucího kolektivů mládeže a dorostu na 10 let členem sboru. Aplikace nemá data k vyhodnocení této podmínky. Ale pokud člen není stejnou dobu členem sboru, tak nemůže být ani vedoucím kolektivu mládeže a dorostu.

### Ochrana osobních údajů

**Údaje zůstávají v tomto prohlížeči.** Aplikace je zpracovává přímo na vašem zařízení a neodesílá importovaný soubor na server. Po načtení se data ukládají do úložiště prohlížeče (Local Storage), aby byla dostupná i při příštím otevření na stejném zařízení a ve stejném profilu prohlížeče.

Export může obsahovat citlivé osobní údaje. Používejte pouze soubory, k jejichž zpracování máte oprávnění. Na sdíleném nebo veřejném počítači data nenačítejte; lidé s přístupem k vašemu profilu prohlížeče mohou mít přístup i k uloženým údajům. Při smazání dat webu v prohlížeči se uložený export odstraní.

### Funguje i offline

Aplikace nepotřebuje internetové připojení ani server. Pokud máte staženou aplikaci a soubor s exportem členů, můžete ji používat i bez připojení k internetu.
