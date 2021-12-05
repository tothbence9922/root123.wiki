### Natív Parser
#### Tesztelés
##### Tesztfájlok
A három caff fájlon kívül több hibás fájllal is teszteltük a parser-t ,ezek megtalálhatóak Parser_test/test_files mappában. Mindegyik fájlban más-más hibás block található. A tesztelés során az általunk elvárt exception-ök jelentkeztek.
##### Fuzzing
Random bemenetre is teszteltünk, erre a célra AFL fuzzer-t alkalmaztunk, ennek a futási eredménye az alábbi ábrán látható.
<br/><img alt="Fuzzing Result" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/fuzzing.PNG"><br/>
##### Memóriaszivárgás
Egy másik fontos szempont volt, hogy a parser ne okozzon memóriaszivárgást ,ezt fejlesztés közben is figyeltük illetve, a kész futtatható fájlt is megvizsgáltuk. A szivárgás detektálására valgrind-ot használtunk aminek kimenete megtalálható a Parser_test mappában valgrind.log néven.
### Webalkalmazás