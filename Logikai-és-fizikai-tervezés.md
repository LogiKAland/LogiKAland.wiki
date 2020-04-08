A logikai és fizikai rendszertervek nagyvonalú vagy részletes rendszertervek, amelyek leírják a rendszer magvalósításának (hogyan) részleteit. A logikai rendszerterv az ideális rendszer terve, amely nem veszi figyelembe a fizikai megszorításokat, csak a rendszer saját megszorításait.Itt ismerni kéne a programot! Arra gondol, hogy először megírjuk a kezelő felületet, metódusok ezt és ezt kell ide létrehozni, ezután az activity 1, activity 2 stb-Jól gondolom?????
A fizikai rendszerterv a logikai rendszerterv finomítása. A finomítás során figyelembe vesszük a fizikai megszorításokat. Gyakran úgy tűnik, hogy a logikai és a fizikai modell nagyon távol áll egymástól, mert ha a logikai modellben vázolt megoldás például túl lassú lenne, akkor a fizikaiban egy teljesen másik megoldást kell leírni. Nekünk nem fog a fizikai rendszerterv eltérni, ennek reményét fejezzük ki!!!!
A rendszerterv alapja a funkcionális specifikáció. Míg a funkcionális specifikáció a felhasználó szemszögéből írja le a rendszert, addig a rendszerterv a programozók, illetve üzemeltetők szemszögéből.
Egy rendszerterv általában az alábbi fejezetekből és alfejezetekből áll: Itt a dokumentáció feltevésének beosztása, a program feltevésének beosztása, mintha külön-külön írtuk volna. Az ütemterv a beosztás.A rendszer célja, projekt terv, szerepkörök felülről másolhatók.
_* A rendszer célja_
_* Projekt terv_
* o Projektszerepkörök, felelősségek-az erőforrásoknál írtam ilyet, és Heni kivételével mindenkinek egyforma. Másolható ide. 
* Szotverfejlesztő  felelős a projekt elkészültéért, közös megvalósításáért.
* o Projektmunkások és felelősségeik 
A projektben résztvevő csoporttársak, akik együttesen felelnek a szoftver elkészültéért. 
* o Ütemterv 
* o Mérföldkövek 
1. dokumentáció elkészítése, a projekt csapat elkészíti a LogiKAland című játék teljes Életút dokumentációját, kidolgozza a fejlesztés menetét, ütemét, részletesen meghatározzak a projekt kivitelezését._
1. alap program elkészítése, a fejlesztői csapat a dokumentáció alapján elkészíti a projektben szereplő LogiKAland játék alapprogramját_
1. program pályákkal bővítése, az alap programot kibővíti 3 pályával, activityvel_
1. tesztelés, elsőként a fejlesztői csapat alfa, béta és felhasználó szintű tesztelés végez _
1. projekt befejezése (teszt eredmények összegzése) a tesztelés után felmerült pozitív és negatív észrevételek kezelése, a LogiKAland játék fejlesztésének lezárása_
_*  Üzleti folyamatok modellje esetünkben nem relaváns_
* o Üzleti szereplők 
* o Üzleti folyamatok 
* o Üzleti entitások 
_*  Követelmények _
* o Funkcionális követelmények 
* o Nemfunkcionális követelmények 
* o Törvényi előírások, szabványok 

* ∙ Funkcionális terv 
* o Rendszerszereplők 
* o Rendszerhasználati esetek és lefutásaik 
* o Határosztályok 
* o Menü-hierarchiák 
* o Képernyőtervek 
_*  Fizikai környezet _
* o Vásárolt softwarekomponensek és külső rendszerek 
* o Hardver és hálózati topológia 
* o Fizikai alrendszerek 
* o Fejlesztő eszközök 
* o Keretrendszer (pl. Spring) 
_*  Absztrakt domain modell _
* o Domain specifikáció, fogalmak 
* o Absztrakt komponensek, ezek kapcsolatai 
_*  Architekturális terv _
* o Egy architekturális tervezési minta (pl. MVC, 3-rétegű alkalmazás, …) 
* o Az alkalmazás rétegei, fő komponensei, ezek kapcsolatai 
* o Változások kezelése 
* o Rendszer bővíthetősége 
* o Biztonsági funkciók 
_*  Adatbázis terv _
* o Logikai adatmodell 
* o Tárolt eljárások 
* o Fizikai adatmodellt legeneráló SQL szkript 
_*  Implementációs terv_ 
* o Perzisztencia-osztályok 
* o Üzleti logika osztályai 
* o Kliensoldal osztályai 
_*  Tesztterv _
Alfa, béta és felhasználó átvételi teszt valósul meg a fejlesztés során. Mindhárom teszt során a kész szoftver teljes körűen kerül tesztelesre csak más más felhasználó körben, amennyiben szükséges a visszajelzések, értékelések után egy egy tesztszint befejezését követően módosulhat a szoftver. HA GONDOLJUK AZ ÖSSZES FUNKCIÓT, GOMBOT LEHET/KELL RÉSZLETEZNI, CSAK ANNYIRA NEM ISMEREM
_*  Telepítési terv _
Esetünkben nem releváns, online fut a szoftver és nem kell külön a felhasználóknak telepíteni. ???????
_*  Karbantartási terv _
