# sdh_vyznamenani
Webová stránka v jednom souboru pro vizualizaci dat z centrální evidence SH ČMS a kontrolu offline kopii evidence a kontrolu dostupnosti vyznamenání pro členy sboru SDH

Obsahuje také přehled narozenin členů s vyhledáváním, řazením a nastavitelnými věkovými výročími.

Kliknutím na jméno v přehledech členů, vyznamenání nebo narozenin se otevře detail člena s udělenými, dostupnými, příští rok dostupnými a nedostupnými vyznamenáními včetně vyhodnocení jejich podmínek.

V menu „Strom vyznamenání“ je dostupný interaktivní přehled vyznamenání podle úrovně udělování; kliknutím na položku se zobrazí její popis a podmínky.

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

### Ochrana osobních údajů

**Údaje zůstávají v tomto prohlížeči.** Aplikace je zpracovává přímo na vašem zařízení a neodesílá importovaný soubor na server. Po načtení se data ukládají do úložiště prohlížeče (Local Storage), aby byla dostupná i při příštím otevření na stejném zařízení a ve stejném profilu prohlížeče.

Export může obsahovat citlivé osobní údaje. Používejte pouze soubory, k jejichž zpracování máte oprávnění. Na sdíleném nebo veřejném počítači data nenačítejte; lidé s přístupem k vašemu profilu prohlížeče mohou mít přístup i k uloženým údajům. Při smazání dat webu v prohlížeči se uložený export odstraní.

### Funguje i offline

Aplikace nepotřebuje internetové připojení ani server. Pokud máte staženou aplikaci a soubor s exportem členů, můžete ji používat i bez připojení k internetu.

> Výpočty nároků na vyznamenání jsou orientační a nenahrazují kontrolu úplnosti evidence ani rozhodnutí příslušného orgánu.
