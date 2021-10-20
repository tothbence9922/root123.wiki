## Követelmények

### Funkcionális követelmények
A funkcionális követelmények a feladat leírásából származnak. 
* A rendszernek két fő aktora van:
  * felhasználó 
  * adminisztrátor

* A felhasználó képes:
  * Regisztrálni a webáruház rendszerébe
  * Bejelentkezni az áruházba
  * CAFF formátumú animációkat keresni, letölteni, feltölteni
  * CAFF formátumú animációkhoz megjegyzéseket fűzni
* A felhasználó use-case diagramja<br/>  
<br/><img alt="User use-case diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/user_usecase.png"><br/>
**1.ábra** User use-case diagram
* Az adminisztrátor képes:
  * Bejelentkezni az áruházba
  * CAFF formátumú animációkat törölni
  * Megjegyzéseket törölni, moderálni
  * Felhasználókat tiltani
* Az adminisztrátor use-case diagramja  
<br/><img alt="Admin use-case diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/admin_usecase.png"><br/>
**2.ábra** Admin use-case diagram
### Biztonsági követelmények és célok
A rendszer biztonsági követelményeit a CIA és AAA által meghatározott kategóriákba csoportosítjuk.
<br/><img alt="A rendszer és környezete" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/system_environment.png"><br/>
**3.ábra** A rendszer és környezete
#### Confidentiality - Bizalmasság
* A felhasználók csak a saját bizalmas adataikat láthatják.
* Az adminisztrátor csak a saját bizalmas adatait látja.

#### Integrity - Integritás
* A felhasználók csak a saját bizalmas adataikat módosíthatják.
* Az adminisztrátor csak a saját bizalmas adatait módosíthatja.

#### Availability - Elérhetőség 
* A vásárlók bármikor kereshetnek, tölthetnek le és fel CAFF fájlokat, fűzhetnek hozzájuk kommenteket.
* Az adminisztrátor bármikor törölhet felhasználókat és kommenteket.
* Az adminisztrátor bármikor bannolhat/unbannolhat vásárlókat.
* A rendszer minden modern böngészőt támogat.

#### Authentication - Autentikálás
* A vásárlók csak bejelentkezés után használhatják a webáruház funkcionalitásait.
* A vásárlók regisztrálását maguk végzik el.
* Az adminisztrátor csak bejelentkezés után hajthatja végre az előbb felsorolt műveleteket.
* Az adminisztrátor egyedüli entitás, aki már regisztrálva van a rendszerbe.


#### Authorization - Autorizáció\
Minden művelet szerepkörhöz kötött. Ahogy ezt korábban is definiáltuk két szerepkör van: felhasználó és adminisztrátor.
* CAFF formátumú animációkat letölteni, feltölteni, hozzájuk kommenteket fűzni csak vásárló tud.
* CAFF formátumú animációkat keresni vásárló és adminisztrátor tud.
* A vásárló képes a saját maga által feltöltött CAFF formátumú animációk módosítására, törlésére.
* Az adminisztrátor képes az összes feltöltött CAFF formátumú animáció módosítására, törlésére.
* Felhasználókat törölni, bannolni, unbannolni csak adminisztrátor tud.


#### Auditing - Auditálás
* Minden aktor - felhasználó és adminisztrátor - minden tevékenységét naplózni kell.

### Threat assessment
#### Assetek megállapítása
* Fizikai asset-ek\
  A webshop üzemeltetéséhez szükséges hardverek
* Ilyen lehet bárminemű szerver, legyen az kiszolgáló vagy adattárolást megvalósító komponens.
* Ide vehetőek a szerverek és felhasználók közti hálózati elemek.\
Megjegyzendő, hogy mindezek a konkrét megvalósítástól függően akár egy harmadik félhez is tartozhatnak üzemeltetés terén.

* Emberi asset-ek
  * Emberi asset-ek alatt a webshopon lévő felhasználókat értjük amit két hozzáférési jog alapján két csoportba oszthatunk:
    * Felhasználó
    * Admin
* Logikai asset-ek
Ide értendők a rendszer működése során felhasznált, tárolt, processzált adatok, információk és mindazon komponensek, melyek ezekkel az adatokkal vagy egy másik komponenssel interakcióba lépnek.\

* A szoftver által felhasznált, tárolt, processzált adatok a következők:
  * Felhasználói adatok (email, jelszó, […])
  * CAFF formátumú fájlok adatai (képek, metaadatok, stb.)
  * Az animációkhoz fűzött kommentek adatai (szöveg, felhasználó, dátum, […])
  * A felhasználói tevékenységek naplózásának adatai

* Komponensek:
  * Autentikációs komponens\
Mivel minden funkció bejelentkezéshez kötött, ez a komponens felel a felhasználók belépési adatainak ellenőrzésért.
  * Felhasználói adatkezelő\
A felhasználó adatok felvételéért felel a regisztráció során, valamint bármilyen felhasználói adatot érintő módosításnál, lekérdezésnél ő felel az adatbázissal való kapcsolatért, a lekérdezések, módosítások végrehajtásáért
  * Hozzáférés-védelmi komponens\
Egy kiadott parancs esetén el kell dönteni, hogy a parancsot kiadó felhasználónak van-e hozzáférése az adott funkcióhoz. Ezért felel a komponens.
  * Webszerver\
Ide futnak be a webalkalmazástól a HTTP kérések és ez irányítja a kérésnek megfelelő funkció-elérést valamelyik másik komponens felé, majd adja vissza a kérésnek megfelelő választ.
  * CAFF fájlkezelő\
        Ez a komponens felel bármi CAFF fájllal történő interakció végrehajtásáért onnantól kezdve, hogy kapcsolatot tart pl. a hozzáférés-védelmi komponenssel is az interakció felhasználó általi végrehajthatóságának lekérdezéséért, de a fájlok parseolása is feladata.
  * Megjegyzés adatkezelő\
A CAFF fáljlokhoz fűzhető kommentekkel történő interakciókért felel.
  * Napló adatkezelő\
Mivel minden felhasználói tevékenységet naplózunk, ezért egy külön komponens foglalkozik ennek végrehajtásával, a naplóbejegyzések elérésével, kereshetőségével.

<br/><img alt="A rendszer adatfolyam ábrája az Use-case-ek illetve az Assetek alapján" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/data_flow_diagram.png"><br/>
**4.ábra** A rendszer adatfolyam ábrája az Use-case-ek illetve az Assetek alapján
#### Támadó modell kidolgozása
A STRIDE keretrendszer alkalmazásával soroljuk fel az egyes támadási módok lehetséges alkalmazását a rendszerrel szemben.
* Spoofing - Megszemélyesítés\

A támadó lehet külső vagy belső aktor. Egy belső támadó - egy vásárló - más felhasználónak vagy adminisztrátornak adva ki magát a következő támadásokat hajthatja végre:
  * Adminisztrátorként adatot módosíthat, törölhet
  * Más felhasználónak kiadva magát kommentelhet\
Egy külső támadó bármilyen felhasználó nevében megpróbálhat cselekedni.

* Tampering - Hamisítás\

Hamisítás esetén a támadó a rendszer implementálási sérülékenységeit kihasználva különböző bizalmas adatokat változtat meg az ezeket perzisztensen tároló adatbázissal interakcióba lépve. Jelen esetben ez érinthet a felhasználókat érintő személyes információkat (email, jelszó), vagy a rendszerben elérhető CAFF formátumú animációs fájlok megváltoztatását.
* Repudiation - Tevékenységek letagadhatósága\

A tevékenységek letagadhatatlanságát azok naplózásával lehet kiküszöbölni. Azonban fel kell készülni arra, hogy a támadó megpróbálhatja manipulálni a log üzeneteket, amik az általa végrehajtott műveletekkor keletkeznek, ezzel hamis adatot küldve a logfile-ba, ezzel elrejtve akár a kilétét (más user nevét loggolva).
* Information disclosure - Információ szivárgás\

Bármilyen bizalmas információ kiszivárgása és illetéktelen kezekbe jutása veszélyt jelent a rendszerre nézve. Ez az információ lehet a felhasználókhoz köthető, de mivel maguk az animációk is regisztrált felhasználók által láthatóak csak (és kereshetőek, letölthetők, stb.), így azok is bizalmas információnak tekinthetők. 

* Denial of service - Szolgáltatás-megtagadás\

Erről beszélhetünk, ha a webáruház akár egyetlen funkcionalitása is elérhetetlenné válik, pl. ha egy botnet requestek tömegével terheli a webszerver erőforrásait.

* Elevation of privilege - Jogosultsági szint emelése\

A támadó felhasználói rangból adminisztrátori rangra léphet, ezzel elérve azokat a funkciókat amik addig számára elérhetetlenek voltak, mint például az adatok módosítása vagy törlése.

### Szükséges biztonsági funkcionalitások
A követelmények felsorolásával, a threat assessmentet elvégezve tehát elérendő cél a biztonságos adattárolás - pl. jelszavak esetében hashelés, sózás -, szerepkör-alapú autorizáció, minden tevékenységre kiterjedő naplózás, felhasználó-menedzsment biztonságos regisztrációs folyamattal, felhasználó alapú adat-hozzáférés, jelszó alapú autentikáció.
## Architektúra tervek
### A rendszer struktúrája
* Interfészek:
  * Regisztráció:\
Ezen az interfészen keresztül regisztrálhatnak a felhasználók és adminisztrátorok

  * Bejelentkezés:\
Ezen az interfészen keresztül jelentkezhetnek be a felhasználók és adminisztrátorok a rendszerbe.

  * Kommentelés:\
A felhasználók ezen az interfészen keresztül hagyhatnak kommenteket a kiválasztott animáció alatt.

  * Böngészés:\
A felhasználó ezen az interfészen keresztül a kereshet a már  feltöltött animációk között

  * Animáció feltöltése:\
A felhasználók ezen az interfészen keresztül tölthetik fel az általuk kiválasztott animációt a rendszerbe.

  * Animáció letöltése:\
A felhasználók ezen az interfészen tudják a letölteni azokat az animációkat amihez hozzáférése van( saját, megvásárolt,ingyenes)

  * Felhasználói fiók felfüggesztése:\
Az adminisztrátorok ezen az interfészen keresztül tudnak felfüggeszteni vagy törölni felhasználói fiókokat. A felfüggesztés fel is oldható. 

  * Moderálás:\
Az adminisztrátorok ezen az interfészen keresztül tudnak kommenteket moderálni illetve törölni.\
<br/><img alt="A rendszer architektúráját ábrázoló komponens UML diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/component_diagram.png"><br/>
**5. ábra** A rendszer architektúráját ábrázoló komponens UML diagram

### A rendszer viselkedése
  * Regisztráció\
Egy felhasználó regisztrációs folyamatot mutat be, leellenőrizve, hogy duplikált userek ne létezzenek. A regisztrációs kérést követően az adatbázis adatai alapján ellenőrizzük, hogy nincs-e ütközés a felhasználó nevekben. Ezután létrehozzuk a felhasználót és elküldjük a választ.
<br/><img alt="Regisztráció UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/register_sequence_diagram.png"><br/>
**6.ábra** Regisztráció UML szekvenciadiagram

  * Bejelentkezés\
Egy felhasználó bejelentkezését mutatja be az ábra, a felhasználó elküldi az adatait, ezekkel azonosítjuk a felhasználót és engedélyezhetjük a belépését. A bejelentkezett felhasználó innentől elérheti a képeket és módosíthatja is a sajátjait, illetve kommentelhet.
<br/><img alt="Bejelentkezés UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/login_sequence_diagram.png"><br/>
**7.ábra** Bejelentkezés UML szekvenciadiagram

  * Adatok módosítása\
Az ábrán az látható, ahogy egy adminisztrátor (admin) egy másik felhasználó adatait módosítja, először elküldi a felhasználó nevét, és a módosítandó értékek paramétereit. Ezt követően az adatkezelő megvizsgálja , hogy a megadott felhasználó létezik-e, ha igen akkor végrehajtjuk a módosítást, ellenkező esetben pedig hibával térünk vissza. A felhasználói fiókok felfüggesztése és engedélyezése is ebbe a kategóriába tartozik. 
<br/><img alt="Adatok módosítása UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/user_modification_sequence_diagram.png"><br/>
**8.ábra** Adatok módosítása UML szekvenciadiagram

  * Felhasználó törlése\
Hasonlóan a módosításhoz az admin elküldi a törlendő felhasználó nevét, majd miután az adatkezelő ellenőrizte ,hogy  a megadott user létezik, töröljük azt.
<br/><img alt="Felhasználó törlése UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/user_delete_sequence_diagram.png"><br/>
**9.ábra** Felhasználó törlése UML szekvenciadiagram

  * Hitelesítés\
Az ábra az Authorization folyamatát írja le. Egy felhasználótól érkezett hívás esetén, lekérést indítunk a hozzáférés védelmi komponens felé, ami Login Token és a végrehajtott funkció azonosítója alapján engedélyezi vagy elutasítja az adott műveletet.
<br/><img alt="Hitelesítés UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/auth_sequence_diagram.png"><br/>
**10.ábra** Hitelesítés UML szekvenciadiagram

  * Kommentelés\
Kommentek feldolgozása során összerendeljük az CAFF ID-t a megadott kommenttel. Amennyiben a CAFF-hoz rendelt kommentek között már szerepel a paraméterként küldött ID, frissítjük azt(komment szerkesztés). Ellenkező esetben újat adunk hozzá.
<br/><img alt="Kommentelés UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/comment_sequence_diagram.png"><br/>
**11.ábra** Kommentelés UML szekvenciadiagram

  * CAFF fájl feltöltése\
Egy CAFF fájl feltöltését írja le, először az adatkezelő megnézi, hogy nincs-e ütközés a szerveren, majd generáltat egy előnézetet a CAFF Parser komponenssel. Az előnézettel együtt feltölti ezután a CAFF formátumú fájlt az adatbázisba és elküldi a választ a kliensnek.
<br/><img alt="CAFF fájl feltöltése UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/caff_upload_sequence_diagram.png"><br/>
**12.ábra** CAFF fájl feltöltése UML szekvenciadiagram

  * CAFF fájl letöltése\
Egy CAFF formátumú fájl szerverről való letöltését mutatja be. Először ellenőrzi, hogy létezik-e ilyen kép, majd elindítja a letöltést. A letöltött fájl CAFF formátumban lesz elérhető a kliens számára.
<br/><img alt="CAFF fájl letöltése UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/caff_download_sequence_diagram.png"><br/>
**13.ábra** CAFF fájl letöltése UML szekvenciadiagram

  * CAFF fájl módosítása\
A CAFF formátumú fájl adatainak módosítását mutatja be. A fájlhoz tartozó paramétereket és a fájlnevet megkapva először megkeressük a képet ha létezik. Majd ezután a módosítási kérelmet is elküldjük, amire megkapjuk a választ és az eredményt. Ezután ezt visszaküldjük a kliensnek.
<br/><img alt="CAFF fájl módosítása UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/caff_modification_sequence_diagram.png"><br/>
**14.ábra** CAFF fájl módosítása UML szekvenciadiagram

  * CAFF fájl törlése\
Egy CAFF formátumú fájl törlését mutatja be. A törlést fájlnévvel kezdeményezheti a kliens, a fájlnév alapján megkeressük a fájlt az adatbázisban, először a hozzátartozó kommenteket töröljük, majd magát a fájlt.
<br/><img alt="CAFF fájl törlése UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/caff_delete_sequence_diagram.png"><br/>
**15.ábra** CAFF fájl törlése UML szekvenciadiagram

  * Naplózás\
Két naplózási folyamatot ír le, az egyik esetben a komponenshez érkezett hívást naplózza, először ellenőrzi, hogy a bejegyzés formátuma helyes-e, validálja azt majd elmenti a napló bejegyzést. A második esetben két komponens közötti hívás naplózását láthatjuk, ahol mind a két komponenst azonosítva naplózzuk az eseményt.
<br/><img alt="Naplózás UML szekvenciadiagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/logging_sequence_diagram.png"><br/>
**16.ábra** Naplózás UML szekvenciadiagram

## Tesztelési tervek
### Funkcionális tesztelés
* A funkcionális teszteléshez a Java Spring környezet által nyújtott Spring Boot test-et fogjuk használni ami magával hozza a JUnit teszteket a Hamcrest-et és a Mockito-t.
### Biztonsági tesztelés
* Coding standard kiválasztása
  * Frontenden az ESLint standardot alkalmazzuk.
  * Backenden az alkalmazott keretrendszerhez kialakított szabványt követjük. Ezen felül a CWE top weakness-eit figyelembe vesszük implementáció során, hogy az ismert, kritikus veszélyeket elkerüljük.
* Coding standard betartásához static code analysis tool
  * Mind a Java, mind a C++ kódbázis statikus tesztelésére a SonarCube statikus kód elemző eszközt alkalmazzuk.
* natív CAFF parser dinamikus tesztelése: 
  * Kritikus hibák felderítése AFL fuzzer segítségével
  * Memória szivárgás felderítés, memória analízis Valgrind segítségével
