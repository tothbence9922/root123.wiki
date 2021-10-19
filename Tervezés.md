## Követelmények
### Funkcionális követelmények
Use-case-ek:
* A Felhasználó use-case diagramja
![User use-case diagram](https://github.com/tothbence9922/root123/blob/main/documentation/images/user_usecase.png)

* Az adminisztrátor use-case diagramja
![Admin use-case diagram](https://github.com/tothbence9922/root123/blob/main/documentation/images/admin_usecase.png){:height="50%" width="50%"}

Ezek UML Use-case-en
### Biztonsági követelmények és célok
### Threat assessment
#### Assetek megállapítása
* Assetek megjelenítése adatfolyam diagramon:
  * kliens
  * szerver
  * CAFF feldolgozó
#### Támadó modell kidolgozása
* STRIDE használata
* Abuse case-ek (ezek a felsorolásnál hogy hogy baxhatnak ki velünk)
### Szükséges biztonsági funcionalitások
* Biztonsági követelmények felsorolása
* Biztonsági mechanizmusok felsorolása
## Architektúra tervek
### A rendszer struktúrája ( UML komponens diagram UMLsec profile használatával)
* Szerver oldali komponensek
  * Felhasználói adatok tárolása + feldolgozása
  * CAFF tároló + feldolgozó + natív parser
* Interface-ek minden use-case -hez!!
### A rendszer viselkedése( UML szekvencia diagramok )
* Hiba nélküli lefutások
* Hibás lefutások\
Konzisztensen a komponens diagrammal (komponensek, interface-ek nevei)
## Tesztelési tervek
### Funkcionális tesztelés
### Biztonsági tesztelés
* Coding standard kiválasztása
  * frontend lintelés
  * backend vmi formázási standard
* Coding standard betartásához static code analysis tool
  * sonarcube lehetne ha java v .net
* natív CAFF parser dinamikus tesztelése: 
  * java/.net kódból hívogatva jól viselkedik-e