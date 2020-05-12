# **Tesztelés**
## Tesztelésre azért van szükség, hogy a szoftvertermékben meglévő hibákat még az üzembehelyezés előtt megtaláljuk, ezzel növeljük a termék minőségét, megbízhatóságát. 
### A tesztelés szintjei 
**A tesztelés szintjei a következők:** 
* komponensteszt, 
* integrációs teszt, 
* rendszerteszt,
* átvételi teszt. 
A komponensteszt a rendszernek csak egy komponensét teszteli önmagában. Az integrációs teszt kettő vagy több komponens együttműködési tesztje. A rendszerteszt az egész rendszert, tehát minden komponenst együtt, teszteli. Ez első három teszt szintet együttesen fejlesztői tesztnek hívjuk, mert ezeket a fejlesztő cég alkalmazottai vagy megbízottjai végzik. Az átvételi teszt során a felhasználók a kész rendszert tesztelik. Ezek általában időrendben is így követik egymást.
Gyakori fajtái: 
* unit-teszt, 
* modulteszt. 
A unit-teszt, vagy más néven egységteszt, a metódusokat teszteli. Adott paraméterekre ismerjük a metódus visszatérési értékét (vagy mellékhatását). A unit-teszt megvizsgálja, hogy a tényleges visszatérési érték megegyezik-e az elvárttal. Ha igen, sikeres a teszt, egyébként sikertelen. Elvárás, hogy magának a unit-tesztnek ne legyen mellékhatása. 
A unit-tesztelést majd minden fejlett programozási környezet (integrated development environment, IDE) támogatja, azaz egyszerű ilyen teszteket írni. A jelentőségüket az adja, hogy a futtatásukat is támogatják, így egy változtatás után csak lefuttatjuk az összes unit-tesztet, ezzel biztosítjuk magunkat, hogy a változás nem okozott hibát. Ezt nevezzük regressziós tesztnek. 
A modulteszt általában a modul nem funkcionális tulajdonságát teszteli, pl. sebességét, vagy, hogy van-e memóriaszivárgás.
Az integrációs teszt során a komponensek közti interfészeket, az operációs rendszer és a rendszer közti interfészt, illetve más rendszerek felé nyújtott interfészeket tesztelik. Az integrációs teszt legismertebb típusai: 
* Komponens – komponens integrációs teszt: A komponensek közötti kölcsönhatások tesztje a komponensteszt után. 
* Rendszer – rendszer integrációs teszt: A rendszer és más rendszerek közötti kölcsönhatásokat tesztje a rendszerteszt után. 
A programok, programrészek megírás után cserélődtek egymás között, hogy az integráció létre jöhessen.

Az integrációs teszt az összeillesztés során keletkező hibákat keresi. Mivel a részeket más-más programozók, csapatok fejlesztették, ezért az elégtelen kommunikációból súlyos hibák keletkezhetnek. Gyakori hiba, hogy az egyik programozó valamit feltételez (pl. a metódus csak pozitív számokat kap a paraméterében), amiről a másik nem tud (és meghívja a metódust egy negatív értékkel). Ezek a hibák kontraktus alapú tervezéssel (design by contract) elkerülhetőek. 
Az integrációs teszteket érdemes előrehozni, amennyire lehet, mert minél nagyobb az integráció mértéke, annál nehezebb meghatározni, hogy a fellelt hiba (általában egy futási hiba) honnan származik. Ellenkező esetben, azaz amikor már minden komponens kész és csak akkor tesztelünk, akkor ezt a „nagy bumm tesztnek” (big bang tesztnek) nevezzük, ami rendkívül kockázatos. 
**A rendszerteszt a már kész szoftverterméket teszteli, hogy megfelel-e:**

* a követelményspecifikációnak, 
* a funkcionális specifikációnak, 
* a rendszertervnek. 
Az egymáshoz eljuttatott programrészek által, már mindegyikünk a teljes programról mondott véleményt, majd a mobilra feltöltött programot tesztelgettük.
Az átvételi teszt hasonlóan a rendszerteszthez az egész rendszert teszteli, de ezt már a végfelhasználók végzik. Az átvételi teszt legismertebb fajtái a következők: 
* alfa teszt, a fejlesztő csapat közelebbi munkatársainak tesztje
* béta teszt, fejlesztő csapat által  kiválasztott tanulók tesztje(sajnos a körülmények miatt, csak terv maradt)
* felhasználói átvételi teszt, fejlesztői csapat által tanított csoport  bevonása a tesztelésbe.(sajnos a körülmények miatt csak terv maradt)
**Tesztelési tervezetünk:**
* unit és modellteszt-március vége
* komponens integrációs teszt-április eleje
* rendszer integrációs teszt-április közepe
* alfa teszt-május eleje
* béta teszt- május közepe
* felhasználói teszt-május vége
Utóbbi két tesztelési forma a körülmények miatt elmaradt!
A tesztelés megvalósulását külön táblázat tartalmazza!
 

 


