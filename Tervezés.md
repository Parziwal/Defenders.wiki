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