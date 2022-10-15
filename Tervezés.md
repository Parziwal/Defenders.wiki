## Funkcionális követelmények 
### Use case-ek
A rendszerben 2 típusú felhasználó szerepel: egyszerű felhasználók és adminisztrátorok. 
- A felhasználó use case-ei:
  - A felhasználó képes regisztrálni a rendszerbe, majd a regisztrációkor megadott adatokkal belépni.
  - A felhasználó képes CAFF fájlt feltölteni a rendszerbe.
  - A felhasználó képes CAFF fájl letöltésére.
  - A felhasználó tud keresni a CAFF fájlok között.
  - A CAFF fájlokhoz képes megjegyzést fűzni.
  - A felhasználó tudja módosítani a saját személyes adatait.
- Az adminisztrátor use case-ei a felhasználó képességein kívül: 
  - CAFF fájl törlése 
  - Megjegyzés törlése 
  - Megjegyzés módosítása

### Use case diagramok
Mivel az alkalmazásban két féle felhasználó lehetséges, ezért két külön diagramon ábrázoltuk a használati eseteket.

#### Felhasználó use case diagramja

![Use case diagram for user](https://github.com/Parziwal/Defenders/blob/main/images/use_case_user.jpg)

#### Adminisztrátor use case diagramja

![Use case diagram for admin](https://github.com/Parziwal/Defenders/blob/main/images/use_case_admin.jpg)

## Biztonsági követelmények
A funkcionális követelmények meghatározása után felvázolhatóvá válik a rendszer és annak környezete. A rendszert felhasználók és adminisztrátorok használhatják. A rendszerben szükség lesz a felhasználók adatainak, valamint a rendszer által menedzselendő CAFF fájlok tárolására. A felhasználókkal történő interakció bizalmi kérdéseket vet fel.

![Use case diagram for user](https://github.com/Parziwal/Defenders/blob/main/images/security_requirements.jpg)

A rendszer biztonsági követelményei a CIA és AAA kategóriába sorolhatók:

* Bizalmasság (confidentiality)
  * A felhasználók személyes adataihoz csak az adott felhasználó és az adminisztrátor láthatja.
* Integritás (integrity)
  * A felhasználók csak a saját adataikat módosíthatják.
  * A CAFF fájlokhoz fűzött megjegyzéseket csak adminisztrátorok módosíthatják és törölhetik.
  * A rendszerbe feltöltött CAFF fájlokat csak adminisztrátorok törölhetik.
* Elérhetőség (availability)
  * A rendszer felhasználói és adminisztrátorai belépés után bármikor használhatják azokat a funkciókat, amelyekre jogosultak.
  * A rendszer felhasználói a belépés ellenére sem használhatnak olyan funkciókat, amelyekre nem jogosultak. Például egyszerű felhasználók nem törölhetnek a rendszerből CAFF fájlokat.
* Autentikáció (Authentication)
  * Minden felhasználónak be kell jelentkeznie a webshop rendszerbe az elérhető funkciók használatához.
* Autorizáció (Authorization)
  * A megyjegyzések módosítása és törlése, valamint a CAFF fájlok törlése a rendszerből adminisztrátori szerepkörhöz kötött funkció. Minden más funkció bejelentkezés után elérhető.
* Auditálás (auditing)
  * A felhasználók és adminisztrátorok tevékenységeit naplózni kell:
    * Regisztráció
    * Bejelentkezési próbálkozások
    * Sikeres bejelentkezés
    * Műveletek CAFF fájlokkal (feltöltés, letöltés, keresés, megjegyzés, módosítások, törlés)

## Threat assessment

A threat assessment két fő részből áll, az egyik az assetek azonosítása, a másik az ezekre vonatkozó veszélyek felvázolása a STRIDE keretrendszer alapján.

### Assetek azonosítása

Három fajta asset típust különbözetünk meg az alábbiak szerint.

#### Fizikai assetek

A rendszer üzembe helyezéséhez szükség van szerverekre, amin az alkalmazásunk futni fog, és olyan hálózati eszközökre, amin keresztül elérhető lesz a felhasználók számára.

#### Emberi assetek

Az emberi assetek közé tartoznak a felhasználók, akik az alkalmazásunkat használni fogják. A rendszerben két fajta felhasználót definiáltunk a fentebb lévő use case diagramokon: az általános és az admin típusú felhasználókat. Az alkalmazásban lévő funkciókat megkötésekkel érhetik el ezen felhasználók, méghozzá be kell hozzá jelentkezniük.

#### Logikai assetek

A rendszert a felhasználók böngészőn keresztül fogják használni. Az alkalmazás funkcióinak eléréséhez a felhasználóknak hitelesíteni kell magukat, ezért szükség lesz egy authentikációs komponensre. Az authentikációs komponens a felhasználó adataihoz a felhasználói adatkezelő elemen keresztül férhet hozzá, ami egy adatbázisban kezeli ezeket az adatokat. A felhasználók is ezen komponens segítségével kérdezhetik le és módosíthatják személyes adataikat. A rendszerben lévő CAFF kezelő komponens menedzseli a CAFF fájlokat, mint keresés, feltöltés, letöltés, törlés és megjegyzések kezelése. A CAFF parser natív komponens által dolgozza fel ezen fájlokat és a felhasználó számára értelmezhető formátumra hozza. Az alkalmazás egyes műveleteinek engedélyezését vagy tiltását a hozzáférés védelmi komponens biztosítja. Így például a felhasználók nem férhetnek hozzá egymás személyes adataihoz, illetve csak az adminnak van jogosultsága a CAFF fájlok és megjegyzéseik módosításához és törléséhez. Végül van egy naplózó komponens, ami a az alkalmazásban végzett műveleteket rögzíti egy log fájlba.

![System data flow diagram](https://github.com/Parziwal/Defenders/blob/main/images/system_data_flow_diagram.jpg)

### Támadó modell

A támadó modellben az egyes assetek gyengeségeit mérjük fel és azt hogy milyen veszélyeknek vannak kitéve a STRIDE keretrendszer segítségével.

- Megszemélyesítés (spoofing)
    - Egy általános típusú felhasználó admint személyesít meg, és megpróbál egy CAFF fájlt vagy annak a megjegyzését törölni, módosítani.
    - Egy fehasználó egy másik felhasználót személyesít meg, hogy hozzáférjen a személyes adataihoz.
    - A támadók hozzáférést szereznek a rendszer egyik komponenséhez és megpróbálják azt megszemélyesíteni.
- Hamisítás (tampering)
    - A támadó implementációs sérülékenysét kihasználva megváltoztatja a komponensek viselkedését.
    - A támadó hamis adatot helyez el az adatbázisban. Megváltoztatja a felhasználó jogosultságát, vagy hamis CAFF fájlt ad az alkalmazáshoz, ami akár kártékony kódot is tartalmazhat.
- Tevékenységek letagadása (repudiation)
    - A felhasználó végrehajt egy műveletet, ami nem kerül naplózásra, így később nem lesz visszakereshető, hogy ki és mikor végezte el a tevékenységet.
    - Admin visszaél a jogosultságával és kitörli a CAFF fájlokat, de ez nincs naplózva, így nem tudjuk visszakeresni ki tette.
- Információ szivárgás (information disclosure)
    - Az alkalmazásban tárolt személyes felhasználói adatok kikerülnek. 
- Szolgáltatás megtagadás (denial of service)
    - Az alkalmazást túlterheléses támadás éri, ami megbénítja a rendszert. 
- Jogosultsági szint növelés (elevation of privilige)
    - Egy általános jogkörű felhasználó valamilyen támadás révén (pl.: hamisítás, natív komponens kihasználása) admin jogosultságot szerez a rendszerben, így módosíthatja és törölheti a CAFF fájlokat és megjegyzéseket.

## Szükséges biztonsági funkcionalitások

Az alkalmazás funkcióihoz csak hitelesített felhasználók férhetnek hozzá. A hitelesítés böngészőn keresztül történik jelszó alapú authentikációval. A felhasználói fiókok biztonságának növelése érdekében a jelszavak formátumára szabályokat vezetünk be: legalább 8 karaktert hosszúnak kell lenniük, kis- és nagy betűt, valamint speciális karaktert is kell tartalmazniuk. A rendszerben kétféle szerepkört különböztetünk meg általános és admin jogkörű felhasználókat, így az egyes műveletek végrehajtása előtt ellenőriznünk kell az aktuális felhasználó jogosultságát az autorizációs mechanizmus segítségével. Az alkalmazásban az adminisztrátorok teljes jogkörrel rendelkeznek és minden funkcióhoz hozzáférhetnek, így annak érdekében, hogy ne éljenek ezzel vissza és a tetteikért felelőségre vonhatók legyenek a végrehajtott műveleteket naplózni kell. A felhasználók személyes adatait a szivárgás és az illetéktelen hozzáférés ellen védeni kell titkosítással, illetve a jelszavakat hashelve és sózva kell eltárolni. A felhasználó böngészője és a szerver között biztonságos kapcsolatot kell biztosítanunk a lehallgatás és a megszemélyesítéses támadások ellen.