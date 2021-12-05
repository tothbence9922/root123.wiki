### Natív Parser
#### Projekt tartalma
A Parser futtatható egyedülálló alkalmazásként is, a projektben található makefile segítségével, ez a Parser mappában található forráskódókat használja.
A caffparser mappában található fájlok a webalkalmazáshoz szükséges dll előállításához szükségesek.
##### Komponensek
* CIFF - A CIFF fájlok feldolgozásáért es annak adatainak eltárolásáért felel.
* CAFF - A CAFF fejlécet olvassa be és menti el az adatait egészen a CIFF image kezdetéig, azt egy általa példányosított CIFF objektumra bízza.
* ParserException - Általunk definiált exception ami parse-olás közben felmerült hibákról ad visszajelzést.
#### Fejlesztés
##### Caff fájlformátum
A legfontosabb elvárás a parser-rel szemben, hogy detektálja hibás, azaz a megadott formátumtól eltérő caff fájlokat. Hiba esetén exception-el jelezzük a az okot. A következő hibalehetőségeket teszteljük a Parser futása alatt:
* A fejlécek elején található ID helyessége
* Szintén a fejléc mezőkben található "magic" blokkok helyessége
* A length mező értéke egyezik-e a valós hosszal
* Nem történik-e túlindexelés
* A CIFF fájl paraméterei megfelelőek-e (content_size)
* CIFF tag-ek és caption-ök helyessége<br/> 
##### Static code analízis
A fejlesztés során, minden nagyobb mérföldkő után analizáltuk az általunk írt kódot, majd a szoftver (cppcheck) által ajánlott javításokat eszközöltük.
#### Tesztelés
##### Tesztfájlok
A három caff fájlon kívül több hibás fájllal is teszteltük a parser-t ,ezek megtalálhatóak Parser_test/test_files mappában. Mindegyik fájlban más-más hibás block található. A tesztelés során az általunk elvárt exception-ök jelentkeztek.
##### Fuzzing
Random bemenetre is teszteltünk, erre a célra AFL fuzzer-t alkalmaztunk, ennek a futási eredménye az alábbi ábrán látható.
<br/><img alt="Fuzzing Result" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/fuzzing.PNG"><br/>
##### Memóriaszivárgás
Egy másik fontos szempont volt, hogy a parser ne okozzon memóriaszivárgást ,ezt fejlesztés közben is figyeltük illetve, a kész futtatható fájlt is megvizsgáltuk. A szivárgás detektálására valgrind-ot használtunk aminek kimenete megtalálható a Parser_test mappában valgrind.log néven.
### Webalkalmazás