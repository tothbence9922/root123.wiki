## Követelmények
### Funkcionális követelmények
A funkcionális követelmények a feladat leírásából származnak. 
* A rendszernek két fő aktora van:
  * felhasználó 
  * adminisztrátor

* A felhasználó képes:
  * regisztrálni a webáruház rendszerébe
  * bejelentkezni az áruházba
  * CAFF formátumú animációkat keresni, letölteni, feltölteni
  * CAFF formátumú animációkhoz megjegyzéseket fűzni
* A felhasználó use-case diagramja<br/>  
<img alt="User use-case diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/user_usecase.png"><br/>

* Az adminisztrátor képes:
  * bejelentkezni az áruházba
  * CAFF formátumú animációkat törölni
  * Megjegyzéseket törölni, moderálni
  * Felhasználókat tiltani???
* Az adminisztrátor use-case diagramja  <br/>
<img alt="Admin use-case diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/admin_usecase.png"><br/>

### Biztonsági követelmények és célok
<img alt="A rendszer és környezete" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/system_environment.png"><br/>

* Confidentiality - Bizalmasság
  * A felhasználók csak a saját bizalmas adataikat láthatják
  * Az adminisztrátor csak a saját bizalmas adatait látja
* Integrity - Integritás
  * A felhasználók csak a saját bizalmas adataikat módosíthatják
  * Az adminisztrátor csak a saját bizalmas adatait módosíthatja
* Availability - Elérhetőség 
  * A felhasználók bármikor kereshetnek, tölthetnek le és fel CAFF fájlokat
  * Az adminisztrátor bármikor törölhet felhasználókat és kommenteket
  * Az adminisztrátor bármikor bannolhat/unbannolhat felhasználókat
  * A rendszer minden modern böngészőt támogat (i see you IE8)
* Authentication - Autentikálás
  * A felhasználók csak bejelentkezés után használhatják a webáruház felsorolt funkcionalitásait
  * A felhasználók regisztrálását maguk végzik el
  * Az adminisztrátor csak bejelentkezés után hajthatja végre az előbb felsorolt műveleteket
  * Az adminisztrátor egyedüli entitás, aki már regisztrálva van a rendszerbe
* Authorization - Autorizáció\
Minden művelet szerepkörhöz kötött. Ahogy ezt korábban is definiáltuk két szerepkör van: felhasználó és adminisztrátor.
  * CAFF formátumú animációkat letölteni, feltölteni, hozzájuk kommenteket fűzni csak felhasználó tud
  * CAFF formátumú animációkat keresni felhasználó és adminisztrátor tud
  * CAFF formátumú fájlokat törölni csak adminisztrátor tud
  * Felhasználókat törölni, bannolni, unbannolni csak adminisztrátor tud

* Auditing - Auditálás
  * Minden aktor - felhasználó és adminisztrátor - minden tevékenységét naplózni kell

### Threat assessment
#### Assetek megállapítása
* Fizikai asset-ek
  * A webshop üzemeltetéséhez szükséges hardverek
  * Ilyen lehet a TODO
* Emberi asset-ek
  * Emberi asset-ek alatt a webshopon lévő felhasználókat értjük amit két hozzáférési jog alapján két csoportba oszthatunk:
    * Felhasználó
    * Admin
* Logikai asset-ek
  * Komponensek:
    * Autentikációs komponens:\
A keresésen kívül, minden funkció bejelentkezéshez kötött, ez a komponens felel a felhasználók belépési adatainak ellenőrzésért.
    * UserData Manager:\
        A felhasználó adatok felvételéért felel a regisztráció során
* Assetek megjelenítése adatfolyam diagramon:
  * kliens
  * szerver
  * CAFF feldolgozó\
<img alt="A rendszer adatfolyam ábrája az Use-case-ek illetve az Assetek alapján" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/data_flow_diagram.png"><br/>
#### Támadó modell kidolgozása
A STRIDE keretrendszer alkalmazásával soroljuk fel az egyes támadási módok lehetséges alkalmazását a rendszerrel szemben.
* Spoofing - Megszemélyesítés
  * A támadó felhasználónak vagy adminisztrátornak adva ki magát a következő támadásokat hajthatja végre:
    * Adminisztrátorként adatot módosíthat, törölhet
    * Más felhasználónak kiadva magát kommentelhet
    * Más felhasználó által megvásárolt animációkat tölthet le
* Tampering - Hamisítás

* Repudiation - Letagadhatóság
  * A támadó manipulálja a log üzeneteket, amik az általa végrehajtott műveletekkor keletkeznek, ezzel hamis adatot küldve a logfile-ba, ezzel elrejtve akár a kilétét( más user nevét loggolva).
  * A támadó felhasználói rangból adminisztrátori rangra léphet, ezzel elérve azokat a funkciókat amik addig számára elérhetetlenek voltak, mint például az adatok módosítása

* Information disclosure - Információ szivárgás

* Denial of service - Szolgáltatás-megtagadás

* Elevation of privilege - Jogosultsági szint emelése

* Abuse case-ek (ezek a felsorolásnál hogy hogy baxhatnak ki velünk)
### Szükséges biztonsági funcionalitások
* Biztonsági követelmények felsorolása
* Biztonsági mechanizmusok felsorolása
## Architektúra tervek
### A rendszer struktúrája ( UML komponens diagram UMLsec profile használatával)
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
Az adminisztrátorok ezen az interfészen keresztül tudnak kommenteket moderálni illetve törölni.
<img alt="A rendszer architektúráját ábrázoló komponens UML diagram" src="https://github.com/tothbence9922/root123/blob/main/documentation/images/component_diagram.png"><br/>
### A rendszer viselkedése( UML szekvencia diagramok )
* Hiba nélküli lefutások
* Hibás lefutások\
Konzisztensen a komponens diagrammal (komponensek, interface-ek nevei)
## Tesztelési tervek
### Funkcionális tesztelés
* Unit tesztek
### Biztonsági tesztelés
* Coding standard kiválasztása
  * frontend lintelés
  * backend vmi formázási standard
* Coding standard betartásához static code analysis tool
  * sonarcube lehetne ha java v .net
* natív CAFF parser dinamikus tesztelése: 
  * java/.net kódból hívogatva jól viselkedik-e