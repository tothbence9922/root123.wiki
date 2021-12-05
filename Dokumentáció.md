## Natív Parser
### Alap elgondolás
A natív parser mögötti alapelv az volt, hogy egy CAFF fájlok teljeskörű feldolgozását elvégző komponensre épüljön rá egy JNI alapú interoperabilitást biztosító külső interfész, amely egy DLL-ben kiajánlja a backend számára szükséges funkcionalitást.
### Projekt tartalma
A Parser futtatható egyedülálló alkalmazásként is, a projektben található makefile segítségével, ez a Parser mappában található forráskódokat használja.
A caffparser mappában található fájlok (jórészt egyezőek a Parser mappában találhatóakkal) a webalkalmazáshoz szükséges DLL előállításához használatosak.
#### Komponensek
* **CIFF** - A CIFF fájlok adatainak eltárolásáért felel.
* **CAFF** - Egy CAFF fájl teljeskörű parszolását végzi a Header, Credits blokkokon át az egyes CIFF képek beolvasásáig. A művelet során elkészül az első beolvasott CIFF fájlból felépülő BMP kép byte-reprezentációja.
* **ParserException** - Általunk definiált exception ami parse-olás közben felmerült hibákról ad visszajelzést.
* **EasyBMP** - egy külső könyvtár, mely képes BMP fájlok építésére többek között pixel információk alapján. Kissé módosításra került, hogy az elkészült kép szerializálása helyett csak a byte-reprezentációt adja vissza. Forrás: https://github.com/izanbf1803/EasyBMP
### Fejlesztés
#### CAFF fájlformátum
A legfontosabb elvárás a parser-rel szemben, hogy detektálja hibás, azaz a megadott formátumtól eltérő CAFF fájlokat. Hiba esetén exception-el jelezzük az okot. A következő hibalehetőségeket teszteljük többek között a Parser futása alatt:
* A fejlécek elején található ID helyessége
* Szintén a fejléc mezőkben található "magic" blokkok helyessége
* A length mező értéke egyezik-e a valós hosszal
* Nem történik-e túlindexelés
* A CIFF fájl paraméterei megfelelőek-e (content_size)
* CIFF tag-ek és caption-ök helyessége<br/> 
#### Static code analízis
A fejlesztés során, minden nagyobb mérföldkő után analizáltuk az általunk írt kódot, majd a szoftver (cppcheck) által ajánlott javításokat eszközöltük.
#### JNI-alapú külső interfész
A külső interfész megvalósításának elején készült egy egyszerű Java osztály (CAFFParser) mely egy natív függvényt deklarál a következő módon:

`public native CAFFResponse parse(byte[] caff_file);`

A CAFFResponse osztály tárolja a backend számára szükséges információkat a CAFF fájlról, ez a natív metódus visszatérési értéke. A CAFFParser osztályt a javac -h kapcsolójával fordítva generálódott egy natív header fájl, benne az előbbi Java függvény JNI-alapú natív függvényszignatúrájával:

`JNIEXPORT jobject JNICALL Java_jni_jniparser_CAFFParser_parse(JNIEnv *, jobject, jbyteArray);`

Ennek valódi implementációja található a CAFFParserJNI.cpp fájlban. Ebben C++-kompatibilissé konvertáljuk a bemenetet, létrehozzuk a visszatérési CAFFResponse objektumot. Ezután megtörténik az érdemi CAFF parszolás, majd ennek eredményéből kiindulva beállítjuk a CAFFResponse megfelelő mezőit. A parszolás során esetlegesen keletkező ParserException-ök is visszaadásra kerülnek a CAFFResponse külön erre szánt error mezőjében. Az ezt a fájlt (CAFFParserJNI.cpp) is tartalmazó caffparser mappa egy DLL projekt a Visual Studio számára, a projekt buildelése előállítja a megfelelő DLL fájlt.
### Tesztelés
#### Tesztfájlok
A három CAFF fájlon kívül több hibás fájllal is teszteltük a parser-t ,ezek megtalálhatóak Parser_test/test_files mappában. Mindegyik fájlban más-más hibás block található. A tesztelés során az általunk elvárt exception-ök jelentkeztek.
#### Fuzzing
Random bemenetre is teszteltünk, erre a célra AFL fuzzer-t alkalmaztunk, ennek a futási eredménye az alábbi ábrán látható.
<br/><img alt="Fuzzing Result" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/fuzzing.PNG"><br/>
##### Memóriaszivárgás
Egy másik fontos szempont volt, hogy a parser ne okozzon memóriaszivárgást ,ezt fejlesztés közben is figyeltük illetve, a kész futtatható fájlt is megvizsgáltuk. A szivárgás detektálására valgrind-ot használtunk aminek kimenete megtalálható a Parser_test mappában valgrind.log néven.
## Webalkalmazás

### Felhasznált technológiák

#### React
A kliens alkalmazás alapját a React nevű JavaScript könyvtár adja.
Ennek a könyvtárnak főbb előnyei:
* Deklaratív
  * A React JSX -et használ, ami a JavaScript nyelvi szintaxisának kiterjesztése.
Ez lehetővé teszi a webalkalmazás megjelenésének megfogalmazását
JavaScript kód részeként. Ennek számomra talán a legfőbb előnye, hogy
támogatja a következő, 2.2.1.2-es pontban kifejtett Komponens alapú
fejlesztést, illetve a JavaScript objektumok “HTML kódba ágyazása” – itt
valójában JSX kifejezésekbe való ágyazásáról van szó – is könnyen érthető
és közvetlenül, (jQuery, HTML objektumok id alapú referenciája alapján
értékadás nélkül).
* Komponens alapú
  * A React komponens alapú gondolkodás módot “erőltet” a fejlesztőre, ezért
egy OOP nyelvekhez és elvekhez szokott fejlesztőnek könnyű átszokni
‘frontend fejlesztésre’, a kódban megjelenő komponensek külön fájlokban,
effektíve egy átlátható hierarchiába rendezhetőek így könnyen kezelhető,
‘nem spagetti’ kódot kapunk.
Az egyes komponensek (esetemben függvény komponensek [functional
components]) felelősek alapesetben mind saját állapotuk tárolásáért, mind
saját megjelenítésükért - melyet visszatérési értékként adott JSX kifejezés
valósít meg.
* Virtuális DOM fát tart számon
  * A DOM fát - azaz Document Object Model fát - a webalkalmazás (illetve a
böngésző) által megjelenített HTML tagek alkotják.
A Virtuális DOM fa használata a webalkalmazás teljesítmény beli javulását
eredményezi, mivel a Virtuális DOM fa lehetővé teszi az egyes fa elemek
szeparált frissítését anélkül, hogy felesleges elemeket kellene újra renderelnie
a böngészőnek. Ezzel kevesebb számítás szükséges, a teljesítménybeli
javulás egyértelmű eredmény.
* Egyéb könyvtárakkal (Material UI, axios, stb.) magas kompatibilitás
  * A React “csupán” egy JavaScript könyvtár, és “ennek tudatában” nem
feltételezi egyéb technológiák használatát, ezáltal mind a backend (szerver
alkalmazás), mind a többi, frontendhez (kliens alkalmazáshoz) használt
technológiával, könyvtárral általában magas szintű kompatibilitásra
számíthatunk.

#### Styled Components
A kliens alkalmazás React függvény komponenseket használ. Ez azt
eredményezi, hogy nem kellenek bonyolult életciklussal rendelkező,
React.Component -ből származó osztályokat implementálni, így tömörebb,
kifejezőbb kód írható.
A “styled components” könyvtár segítségével az egyes
függvénykomponensek vizuális megjelenítését lehet JavaScript kódban
kialakítani, mellyel – bár kódunk fájlonként bővül – a kódbázis hierarchiája
tisztább, átláthatóbb marad, nincs szükség ‘.css’ fájlokra.

#### Axios

Az kliens alkalmazás a szerver alkalmazással való API kommunikációra az
Axios könyvtárat használja.
Az axios előnyei közé tartozik a beépített Fetch API-val szemben a készen
kapott CSRF/XSRF (cross-site request forgery)-vel szembeni védelem, illetve
az, hogy a kapott válasz egy kész JavaScript objektum így további
átalakítás(ok)ra nincs szükség használatához, továbbá a képessége
opcionális request illetve response interceptorok alkalmazására, melyekkel
könnyedén módosíthatjuk kiküldés előtt HTTP request-jeinket vagy
felhasználás előtt a kapott HTTP response-okat.

#### Redux

A korábban említett Komponens alapú működése a Reactnak nem minden
esetben előny. Könnyen előállhat olyan állapot, amikor ahhoz, hogy egyes
“gyerek” DOM elemekhez eljusson a megjelenítendő adat, az elemek
“szülőjének” - és akár annak a “szülőjének” is tárolnia kell azt, hogy a “gyerek”
objektumhoz továbbíthassák. Ekkor az adat redundánsan többször kerül
tárolásra a DOM fa 3 szintjén.
Erre a problémára kínál megoldást a Redux, mely az alkalmazás állapotát -
vagy annak egy részét “központilag” képes tárolni, így nem szükséges
redundánsan tárolni az adatokat, az a komponens aminek szüksége van rá, a
Redux “store”-ból el tudja érni és felhasználhatja.
A Redux szinkron működésű alapvetően, de a reduxjs-toolkit alkalmazása
lehetővé teszi “asyncThunk”-ok létrehozását, melyek aszinkron műveleteket
képesek a Redux-ba szinkron módon “bekötni”, így például egy aszinkron API
hívás válasza a “komponensek számára” szinkron módon elérhető a Redux
store adott “szeletéből” (slice-ából).

### Megvalósítás

* A kliens alkalmazás egy React projekt templatet használ, melyet az “npx
create-react-app <app-neve>” paranccsal generálhatunk.

#### A projekt hierarchiája

* Az “assets” mappába kerültek a megjelenítéshez
szükséges képek, ikonok.

* A “components” mappába kerültek a React
Funcitonal component-ek, melyeket külön fájlokba
szervezve újrafelhasználhatóvá tettem, elkerülve a
kódduplikációt.

* A constants mappába kerültek a projekthez tartozó
általános konstansok, melyekkel a projekt egyes
részei könnyebben paraméterezhetőek (1 helyen elég
lenne átírni, egyes komponensek ezeket hivatkozva
működnek).

* A pages mappába értelemszerűen az oldalak
kerültek, melyek szintén Functional Component
formájában lettek implementálva, ezek használják az
előzőlegesen definiált komponenseket.

* A redux mappába került az alkalmazás állapotának
egy részét tároló és kezelő redux store illetve a slice-ok.
