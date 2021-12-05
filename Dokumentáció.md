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
#### React
#### React