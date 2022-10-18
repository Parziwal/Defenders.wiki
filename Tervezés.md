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
  - Felhasználó törlése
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

#### A rendszer és környezete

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

#### A rendszer adatfolyam ábrája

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

- Az alkalmazás funkcióihoz csak hitelesített felhasználók férhetnek hozzá. A hitelesítés böngészőn keresztül történik jelszó alapú authentikációval.
- A felhasználói fiókok biztonságának növelése érdekében a jelszavak formátumára szabályokat vezetünk be: legalább 8 karaktert hosszúnak kell lenniük, kis- és nagy betűt, valamint speciális karaktert is kell tartalmazniuk.
- A rendszerben kétféle szerepkört különböztetünk meg általános és admin jogkörű felhasználókat, így az egyes műveletek végrehajtása előtt ellenőriznünk kell az aktuális felhasználó jogosultságát az autorizációs mechanizmus segítségével.
- Az alkalmazásban az adminisztrátorok teljes jogkörrel rendelkeznek és minden funkcióhoz hozzáférhetnek, így annak érdekében, hogy ne éljenek ezzel vissza és a tetteikért felelőségre vonhatók legyenek a végrehajtott műveleteket naplózni kell.
- A felhasználók személyes adatait a szivárgás és az illetéktelen hozzáférés ellen védeni kell titkosítással, illetve a jelszavakat hashelve és sózva kell eltárolni.
- A felhasználó böngészője és a szerver között biztonságos kapcsolatot kell biztosítanunk a lehallgatás és a megszemélyesítéses támadások ellen.

## Architektúra tervek

### Komponens diagram

Az alábbi képen látható a rendszer komponens diagram:
![itsec (6) (2)-komponens drawio](https://user-images.githubusercontent.com/48379676/196265837-6b0dab88-8ecd-44d0-94f4-ada30c984dce.png)

A képen az alábbi interfészeket definiáltuk:
* Regisztráció
  * Email cím és jelszó megadásával bárki létre tud hozni egy új felhasználót
* Bejelentkezés
  * Korábban regisztrált adatokkal történő belépés
* CAFF feltöltése
  * Bejelentkezett felhasználók fel tudnak tölteni CAFF fájlokat
* CAFF letöltése
  * Bejelentkezett felhasználók le tudnak tölteni CAFF fájlokat
* CAFF törlés
  * Admin jogosultsággal rendelkező felhasználó tudja törölni a korábban feltöltött CAFF fájlokat
* CAFF keresés
  * Bejelentkezett felhasználók keresni tudnak a CAFF fájlok között
* Megjegyzés írása
  * Bejelentkezett felhasználók megjegyzéseket tudna írni a CAFF fájlokhoz
* Megjegyzés módosítása
  * Admin jogosultsággal rendelkező felhasználó tudja módosítani a korábban hozzáadott megjegyzéseket
* Megjegyzés törlése
  * Admin jogosultsággal rendelkező felhasználó tudja törölni a korábban hozzáadott megjegyzéseket



### Szekvencia diagrammok
Az alábbi képen ábrázoltuk a rendszer folyamatait.

**Az alábbi képen a regisztráció látható:**

![itsec (6) (2)-regisztráció drawio](https://user-images.githubusercontent.com/48379676/196265868-0350a804-4836-4dd4-bce7-767e7f81650e.png)

**Az alábbi képen a belépés látható:**

![itsec (6) (2)-belépés drawio](https://user-images.githubusercontent.com/48379676/196265876-4be7e4f1-7a7b-44ed-90c3-759955c80883.png)

**Az alábbi képen a CAFF fájl feltöltés látható:**

![itsec (6) (2)-feltöltés drawio](https://user-images.githubusercontent.com/48379676/196265890-7a98e9df-eba1-4d41-aedc-34d9a887b3e1.png)

**Az alábbi képen a CAFF fájl letöltés látható:**

![itsec (6) (2)-letöltés drawio](https://user-images.githubusercontent.com/48379676/196265908-530624c2-0e57-4b0d-9d7f-c86c7c83769e.png)

**Az alábbi képen a CAFF fájl törlése látható:**

![itsec (6) (2)-CaffTörlése drawio](https://user-images.githubusercontent.com/48379676/196266033-995c3a89-391f-48ed-8630-4ea8cf2cfb6d.png)

**Az alábbi képen a CAFF fájl keresése látható:**

![itsec (6) (2)-keresés drawio](https://user-images.githubusercontent.com/48379676/196266042-109fccf9-fb19-4ff1-9095-9fb25803e546.png)

**Az alábbi képen a megjegyzés hozzáadása látható:**

![itsec (6) (2)-megjegyzés drawio](https://user-images.githubusercontent.com/48379676/196266040-d4ef823a-8188-420a-986f-726b24fe3753.png)

**Az alábbi képen a megjegyzés törlése látható:**

![itsec (6) (2)-megjegyzésTörlése drawio](https://user-images.githubusercontent.com/48379676/196266037-38ccf5ec-d995-401b-b84b-781c7655a328.png)

**Az alábbi képen a megjegyzés módosítása látható:**

![itsec (6) (2)-megjegyzésMódosítás drawio](https://user-images.githubusercontent.com/48379676/196266031-79ff4696-b938-41d6-a18f-20a19ad6b807.png)

## Tesztelési tervek

Az fentebb definiált funkcionális és biztonsági követelmények ellenőrzését az alábbiak szerint tervezzük megvalósítani.

A szerver oldalt a tesztelés szempontjából két részre bontottuk. Az egyik a natív CAFF parser, a másik az ASP.NET backend alkalmazás, ami majd ezt a parsert fogja használni.

A CAFF parser C++ nyelven fog készülni, ami teljesítmény szempontjából nagy optimalizációra ad lehetőséget, de a memória kezelésre nagyon oda kell figyelni. A parser komponenst a gyakorlaton ismertet [Valgrind](https://valgrind.org) és [American fuzzy lop](https://github.com/google/AFL) analízis eszközökkel fogjuk megvizsgálni. A Valgrind eszközt memóriaszivárgás érzékeléshez és annak debugolásához fogjuk használni, az American fuzzy lop programot pedig brute-force fuzzoláshoz, vagyis véletlenszerű bemeneti értékek előállításához és kipróbálásához. Emellett a fejlesztéshez során a Microsoft által ajánlott [Security Best Practices for C++](https://learn.microsoft.com/en-us/cpp/security/security-best-practices-for-cpp?view=msvc-170) ajánlásait fogjuk követni, aminek egy részét a Microsoft C++ fordítója alapból is biztosítja.

Az ASP.NET backend alkalmazásunkat funkciónként unit tesztekkel és integrációs tesztekkel fogjuk verifikálni. A biztonsági szempontokat a [.NET Secure coding guidelines](https://learn.microsoft.com/en-us/dotnet/standard/security/secure-coding-guidelines) ajánlásai alapján igyekszünk szem előtt tartani, de nagy részt ezeket a .NET beépítetten biztosítja számunkra.

Az alkalmazás frontend részét Angular keretrendszer segítségével fogjuk megvalósítani. A számunkra szükséges biztonsági követelményeket az Angular beépítetten biztosítja, de [ezeket az irányelveket](https://angular.io/guide/security) igyekszünk szem előtt tartani.

Végezetül a teljes kódbázis, vagyis a natív C++ komponens, az ASP.NET backend és Angular frontend statikus analízisére a [SonarCloud](https://sonarcloud.io)-ot fogjuk használni, amit a CI pipeline-ba is beintegrálunk, hogy a fejlesztés során azonnali visszajelzéseket kapjunk a kódminőséggel, kódolási stílussal, biztonsággal és karbantarthatósággal kapcsolatban.
