Tesztelésre azért van szükség, hogy a szoftvertermékben meglévő hibákat még az üzembehelyezés előtt megtaláljuk, ezzel növeljük a termék minőségét, megbízhatóságát. Abban szinte biztosak lehetünk, hogy a szoftverben van hiba, hiszen azt emberek fejlesztik, és az emberek hibáznak. 
 
A tesztelés után azt tudjuk elmondani, hogy a letesztelt részekben nincs hiba, így nő a program megbízhatósága. 
Ez azt is mutatja, hogy a program azon funkcióit kell tesztelni, amiket a felhasználók
legtöbbször fognak használni. 

Fontos a gyakori hibák kiküszöbölése.

1. A tesztelés hibák jelenlétét jelzi.

2. A tesztelés képes felfedni a hibákat, de azt nem, hogy nincs hiba. Ugyanakkor a szoftver minőségét és megbízhatóságát növeli.
Nem lehetséges kimerítő teszt: Minden bemeneti kombinációt nem lehet letesztelni (csak
egy 10 hosszú karakterláncnak 256^10 lehetséges értéke van) és nem is érdemes. Általában
csak a magas kockázatú és magas prioritású részeket teszteljük.

3. Korai teszt: Érdemes a tesztelést az életciklus minél korábbi szakaszában elkezdeni, mert
minél hamar találunk meg egy hibát (mondjuk a specifikációban), annál olcsóbb javítani. Ez
azt is jelenti, hogy nemcsak programot, hanem dokumentumokat is lehet tesztelni.

4. Hibák csoportosulása: A tesztelésre csak véges időnk van, ezért a tesztelést azokra a
modulokra kell koncentrálni, ahol a hibák a legvalószínűbbek, illetve azokra a bementekre
kell tesztelnünk, amelyre valószínűleg hibás a szoftver (pl. szélsőértékek).

5. A féregirtó paradoxon: Ha az újratesztelés során (lásd később a regressziós tesztet) mindig
ugyanazokat a teszteseteket futtatjuk, akkor egy idő után ezek már nem találnak több hibát
(mintha a férgek alkalmazkodnának a teszthez). Ezért a tesztjeinket néha bővíteni kell.

6. A tesztelés függ a körülményektől: Másképp tesztelünk egy atomerőműnek szánt programot
és egy beadandót. Másképp tesztelünk, ha a tesztre 10 napunk vagy csak egy éjszakánk van.

7. A hibátlan rendszer téveszméje: Hiába javítjuk ki a hibákat a szoftverben, azzal nem lesz
elégedett a megrendelő, ha az nem felel meg az igényeinek. Azaz használhatatlan szoftvert
nem érdemes tesztelni.