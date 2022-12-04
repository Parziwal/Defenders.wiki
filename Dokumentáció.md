# Backend

## Felépítés

A backend 3 részből épül fel az alábbiak szerint:
- `CaffWebApp.Api`: A Web API az authentikációs szerver egy védett erőforrása, ami a webalkalmazás szolgáltatásaihoz biztosít hozzáférést az arra jogosult felhasználóknak. A szerver authentikációért felelős részei is itt vannak megvalósítva.
- `CaffWebApp.BLL`: Az üzleti logikai réteg, kezeli az üzleti folyamatokat és összetettebb adatmódosítási feladatokat valósít meg.
- `CaffWebApp.DAL`: Az adatelérési réteg, ami az adatbázis kontextust, modelleket és a migrációs fájlokat tartalmazza.

Emellett az egyes rétegek unit és integrációs tesztjei a `CaffWebApp.Test` projektben találhatók.

## API réteg

Az API réteg egy ASP.NET Web API típusú .NET 6-os projekt. Az egyes API végpontok swagger leíróval dokumentáltak az alábbi képen látható módon:

![API_Swagger](https://user-images.githubusercontent.com/22746260/205429554-763432bd-5df1-4aa9-ad6e-6b4b146ff6b8.png)

### Authentikáció, Authorizáció, Felhasználókezelés

Az authentikációt a [Duende IdentityServer](https://github.com/DuendeSoftware/IdentityServer) segítségével valósítottuk meg, ami egy OpenID Connect és OAuth 2.0-re épülő keretrendszer, így a lehető legjobb támogatást és biztonságot nyújtja ASP.NET környezetben.

Az alkalmazásban PKCE-enhanced Authorization Code Flow használtunk, ami az egyik legbiztonságosabb megoldások SPA alklamazások authentikációjára. A lényege, hogy a kliens nem tárolhat el biztonságosan "secretet", mivel a forrása elérhető a böngésző számára. Így az OAuth 2.0 Authorization flow egyik típusúsa erre nyújt egy megoldást a PKCE használatával. A PKCE által továbbfejlesztett engedélyezési kódfolyam egy, a hívó alkalmazás által létrehozott titkot vezet be, amelyet az authorization szerver ellenőrizhet, ez a Code Verifier. Így egy rosszindulatú támadó csak az Authorization Code-ot tudja elkapni, és nem tudja kicserélni tokenre a Code Verifier nélkül. Emellett a kliens az access tokent közvetlenül nem kérheti le az Auth szervertől, hanem először kap egy authorization kódot, aminek és a Code Verifier-nek segítségével kérheti azt le.

A bejelentkezési, regisztrációs és felhasználó kezeléshez kapcsolódó oldalak implementációjához szerver oldalon renderelt Razor Pages oldalakat használtunk, amihez az ASP.NET Identity alapból nyújtott támogatást, mint például a felhasználók tárolása, jelszavak hashelése és a szerepkörök menedzselése. Az Angular frontend-ből a backend felé a felhasználó JWT token segítségével authentikája magát, illetve ebben a token-ben van a felhasználó szerepköre is, amely alapján az egyes API végpontokban ellenőrzi a jogosultságát.

## BLL réteg

Az alkalmazás üzleti funkció, szolgáltatásai és az adatátviteli objektumok (Data Transfer Objects) ebben a rétegben találhatók. Az itt található `CaffService` felelős a Caff fájlok fel és letöltésének kezeléséért, illetve a metaadatok lekéréséért. A `CommentService` felelős a Caff fájlokhoz tartozó kommentek kezeléséért. A `UserService` a rendszerben lévő felhasználók lekérdezését és törlését végzi. Végül a `ParserService` osztályban van összeintegrálva a backend alkalmazás a C++ parser-al, vagyis itt történik a feltöltött Caff fájlok feldolgozása. A C++ parser használatához leforsítottuk azt DLL fájllá, majd a DllImport attribútum segítségével behivatkoztuk.

## DAL réteg

Az alkalmazás Code First megközelítést választottunk, vagyis az ebben a rétegben lévő C# modell és kontextus osztályokból generáljuk ki az SQL scriptet, amivel migráljuk, majd az adatbázist. Az adatbázis egy Microsoft SQL Server használja, aminek eléréshez Enity Framework Core-t használtunk. 

## Tesztelés

A unit tesztek elkészítéséhez a .NET xUnit könyvtárát használtuk, integrációs tesztekhez ugyan ezt kiegészítve az ASP.NET TestHost komponensével. A unit tesztekkel a BLL réteg szolgáltatásait teszteltük ki függőségeik nélkül. Az adatbázis kimock-olásához egy memóriabeli SQLite adatbázist használtunk. Az integrációs teszteknél már az alkalmazást valódi függőségeivel teszteltük, vagyis az adatbázisnak már a ténylegesen is használt MSSQL alkalmaztuk, a JWT token-es authentikációt is leellenőriztük, és a parser-t sem mock-oltuk ki. Az egyes tesztek függetlenségének megőrzéséért mindegyik teszt egy tranzakcióban futott, amit a teszt végeztével rollback-eltünk. A JWT tokenes authentikációnál mock-oltuk a BackChannelt, hogy az openid-configuration és az openid-jwk fájlokhoz hozzáférhessünk manuális módon. Végül HttpClient-el végighívtuk az összes API végpontot, minden ágat lefedve. Az tesztelési eredmények az alább láthatók: 

![TestResult](https://user-images.githubusercontent.com/22746260/205430842-f703c7c3-0071-4c61-b05a-2408e29c7c1f.png)

![TestCoverage](https://user-images.githubusercontent.com/22746260/205430893-038e2239-fafb-4c44-ab34-fa88a9676650.png)

## Naplózás

A naplózást a [Serialog](https://serilog.net) könyvtár segítségével valósítottuk meg. Alapvetően minden az API-hoz beérkező kérést naplózunk a consol-ra és fájlba is.

# Frontend

Az alkalmazás kliensoldali részének a megvalósításához az Angular keretrendszert használtuk. A választás azért erre a keretrendszerre eset, mert modern eszközöket biztosít a felhasználói felületek kialakításához. Az oldalakat komponensekből építettük fel. A komponensek stílusának kialakításához a Bootstrap CSS könyvtárat használtuk. A szerveroldali kommunikációt kiszerveztük önálló szolgáltatásokba. Ezeknek a szolgáltatásoknak a megvalósítását az NSwagStudio eszköz automatikusan generálta.

## Oldalak

### Kezdőképernyő

Ezt az oldalt a HomeComponent valósítja meg. Ez az oldal fogadja a felhasználót, amikor először megnyitja az alkalmazást. Itt a logó alatt megtalálható a bejelentkezés gomb, aminek a segítségével elkezdhei a felhasználó a bejelentkezési folyamatot.

![Home](https://user-images.githubusercontent.com/22746260/205486071-5a578805-4629-4af5-b9a5-7694603974b3.png)

### Bejelentkezési oldal

A felhasználó ezen az oldalon tud bejelentkezni az email címe és a jelszava megadása után. A jelszónak tartalmaznia kell kis és nagy betűt, számot és speciális karakter, minimum 8 hosszúnak kell lennie. A felhasználó nem rendelkezik még fiókkal, akkor erről az oldalról tud elnavigálni a regisztrációs oldalra.

![Login](https://user-images.githubusercontent.com/22746260/205486092-edc351d3-b96b-4cdf-889b-064b2a41d45a.png)

### Regisztrációs oldal

A felhasználó az adatai megadása után ezen az oldalon tud fiókot létrehozni.

![Register](https://user-images.githubusercontent.com/22746260/205486106-7108f50d-fea9-41dd-aafb-3923855d1f3a.png)

### CAFF list oldal

Ezt az oldalt a ListPageComponent valósítja meg. Itt láthatja a felhasználó az összes feltöltött CAFF fájl alapvető adatait. Lehetőség van innen megnyitni a CAFF fájlok részletes adatait tartalmazó oldalakat is. Emellett az oldal tetején biztosítunk egy keresősávot, ahol a begépelt szöveg alapján keresni lehet a CAFF fájlok között. Ezen az oldalon kapott helyet a fájlfeltöltés gomb is, amivel új CAFF fájlt tudunk feltölteni a számítógépünkről az alkalmazásba.

![CaffList](https://user-images.githubusercontent.com/22746260/205486236-2ba2fbc4-e794-4ab5-9bd9-6d7bdf9ff0a3.png)

### CAFF részletek oldal

Ezt az oldalt a DetailsPageCompoment valósítja meg. A felhasználó itt tudja megnézni a CAFF fájl tulajdonságait és magát az animált képet, illetve le is tudja tölteni, ha szeretné. A felhasználók megjegyzéseket is tudnak hozzáadni az egyes CAFF fájlokhoz. A megjegyzések kezelését kiszerveztük egy külön CommentComponent komponensbe. Ha a bejelentkezett felhasználó rendelkezik Admin jogosultsággal, akkor ezen az oldalon tudja törölni az egyes CAFF fájlokat. Emellett ő tudja módosítani és törölni is a hozzáadott megjegyzéseket.

![CaffDetails](https://user-images.githubusercontent.com/22746260/205486181-a5185ef2-558e-4ae7-bfc3-a6834812f1da.png)

### Admin oldal

Ezt az oldalt az AdminPageComponent valósítja meg. Erre az oldalra csak az Admin jogusultságú felhasználók tudnak elnavigálni. Itt látják a felhasználókat, ha szükséges tudnak törölni regisztrált felhasználót.

![Admin](https://user-images.githubusercontent.com/22746260/205486269-6e692e23-3e8f-4794-a5e3-ea08fd9aef81.png)

### Call-back komponensek

A bejelentkezés és kijelentkezés során szükség van úgynevezett callback komponensekre. Ezek a komponensek nem jelenítenek meg a felhasználó számára információt, funkciójuk az, hogy kliensoladlon kezeljék a felhasználót azonosító tokent, majd átirányítsák a megfelelő oldalra.

### Felhasználó adatainak kezelése

A felhasználó ezen az oldalon tudja megváltoztatni adatait.

![ManageAccount](https://user-images.githubusercontent.com/22746260/205486331-ce6f10ee-befd-4dbe-b50d-777be62410b3.png)

# Parser

## Fordítás

A natív parser forráskódja az src/CaffWebApp.Parser mappában található a Makefile-lal együtt. A fordításhoz szükségesek a forrásfájlok és a g++ fordítóeszköz. A fordítás az egyszerű `make` paranccsal lehetséges. Ez létrehoz egy CaffParser futtatható fájlt. A `make clean` parancs pedig törli a generált binárisokat.

## Használat

A használat nagyon egyszerű. A program pontosan egy paramétert vár, ami a CAFF fájl elérési útvonala. A program elkészít egy GIF fájlt, kiírja a metaadatokat a konzolra és készít egy `.metadata` fájlt is mellette, amelyet beolvas a backend, hogy el tudja menteni az adatbázisba, majd kitörli a metadata fájlt. Az alábbi képen látható a konzolos kimenete a futásnak.

![ConsoleParser](https://user-images.githubusercontent.com/61208246/205511701-d5d7f6b0-04e5-4a73-9304-0c49d0eeca0e.png)

Emellett a dinamikusan csatolt dll fájlként is lehet importálni az adott technológiához megfelelő módszerrel, majd meghívni az `int ParseCaffFile(const char* filePath, const char* outputPath)` metódust, amely egy számot ad vissza, amellyel jelzi, hogy ha sikeres volt a feldolgozás (0, ha igen) és paraméterül várja a caff file elérési útvonalát, illetve a kimeneti fájl elérési útvonalát. A kimeneti fájlt létrehozza és sikeres futás esetén GIF fájlt hoz létre.

## Külső könyvtár

A natív parsert a parser beadási idejére nem GIF hanem BMP formátumba mentettük ki. Ez annyi BMP képet jelentett ahány CIFF kép volt a CAFF fájlban. A végső beadásnál is minden maradt a régi, csak a bemenet ellenőrzése után már nem különböző BMP fájlokat hozunk létre, hanem egy GIF fájlt, amit a [gifanim](https://github.com/fyngyrz/gifanimcplusplus) könyvtár segítségével készítünk el.

## Memória szivárgás vizsgálat

A memory leak vizsgálatához a valgrind Memcheck funkcióját használtuk

![image](https://user-images.githubusercontent.com/61208246/205515419-31bfa04e-62a5-4848-85c7-cad14f83770d.png)

# Kód analízis eszköz

A teljes kódbázis, vagyis a natív C++ komponens, az ASP.NET backend és Angular frontend analízisére a [SonarCloud](https://sonarcloud.io/)-ot használtuk, amit a CI pipeline-ba is beintegrálunk, hogy a fejlesztés során azonnali visszajelzéseket kapjunk a kódminőséggel, kódolási stílussal, biztonsággal és karbantarthatósággal kapcsolatban.

Minden a három részhez külön workflow definiáltunk, amik csak az adót rész módsítása esetén futnak le a main brach-be történő pull request nyitásakor, illetve a mergelés után. A main ágra külön branch protection definiáltunk, hogy közvetlenül ne lehessen a main ágat módosítani, és minden esetben lefussanak a kiértékelése.

Az SonarCloud által generált kiértékelések az alább találhatók:
- [Backend](https://sonarcloud.io/summary/overall?id=Parziwal_Defenders_API)
- [Frontend](https://sonarcloud.io/summary/overall?id=Parziwal_Defenders_Frontend)
- [Parser](https://sonarcloud.io/summary/overall?id=Parziwal_Defenders_Parser)