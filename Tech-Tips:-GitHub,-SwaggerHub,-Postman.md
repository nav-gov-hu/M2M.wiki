Az M2M fejlesztésekhez kapcsolódóan a NAV különböző, szoftverfejlesztőknek szánt támogató termékeket is publikál. Akiknek a sokat emlegetett GitHub, SwaggerHub és Postman kifejezések nem mondanak sokat, azok számára az alábbiakban röviden összefoglaljuk, hogy melyik platformon keresztül milyen támogatást biztosítunk.

# Github

**Hozzáférés**: https://github.com/nav-gov-hu/M2M 

**Mi az a GitHub?**

A GitHub egy népszerű, webalapú szolgáltatás, amely a Git nevű nyílt forráskódú verziókezelő rendszerre épül. Fő célja, hogy platformot biztosítson a szoftverfejlesztők számára a közös munkához, a projektek tárolásához és a verziók kezeléséhez.

Egyszerűen fogalmazva a GitHub:

* Kódmegosztó platform: Lehetővé teszi a fejlesztőknek, hogy a forráskódjukat (ún. "repository"-kban vagy adattárakban) online tárolják és megosszák másokkal.
* Közösségi tér: Egyfajta "közösségi hálózat programozóknak", ahol mások projektjeit is meg lehet nézni, követni, és akár hozzá is lehet járulni azok fejlesztéséhez ("forkolás" és "pull request"-ek segítségével).
* Együttműködési eszköz: Funkciókat kínál a csapatmunkához, például hibakövetést ("issues"), projekttervezést és dokumentációkezelést, megkönnyítve a szoftverfejlesztési életciklus egészét.

A Git biztosítja a helyi verziókezelést, míg a GitHub egy felhőalapú felületet ad ehhez, kibővítve azt számos kiegészítő szolgáltatással, így téve a modern szoftverfejlesztés egyik legfontosabb eszközévé.

**Hogyan használjuk a GitHub-ot az M2M-ben?**

Ez a fejlesztőknek szánt elsődleges oldal, ahol a fejlesztéshez szükséges fájlokat, leírásokat találják meg.

Többek között:

* Interfész specifikációs dokumentumok
* Interfész leíró fájlok (REST/SOAP)
* Minta projektek (sample mappa)
* Fejlesztői GYIK
* Fejlesztői Wiki oldal

Valamint ide kerülnek ki a verziókiadásokkal kapcsolatos közlemények, amikre értesítést tudnak beállítani maguknak a fejlesztők és itt tudnak feltenni publikus kérdéseket a tesztkörnyezettel és fejlesztési témákkal kapcsolatban.

# SwaggerHub

**Hozzáférés**: https://app.swaggerhub.com/search?owner=NAVGOVHU 

**Mi az a SwaggerHub?**

A SwaggerHub egy együttműködésen alapuló, integrált API (alkalmazásprogramozási felület) fejlesztési platform, amelyet a SmartBear Software fejlesztett ki, ugyanaz a cég, amely az open-source Swagger eszközök (például Swagger Editor, Swagger UI) mögött áll.

A SwaggerHub célja, hogy központi helyet biztosítson az API-k teljes életciklusának kezeléséhez, a tervezéstől a dokumentáción át a tesztelésig.

Főbb funkciói és jellemzői:

* API tervezés és specifikáció: Lehetővé teszi API-k definiálását az OpenAPI Specification (OAS), korábbi nevén Swagger specifikáció, vagy az AsyncAPI specifikáció használatával.
* Együttműködés: Felhőalapú platformként támogatja a csapatmunkát, lehetővé téve a fejlesztők számára, hogy közösen dolgozzanak az API definíciókon, verziókövetéssel és hozzáférés-szabályozással.
* Automatizált dokumentáció: Interaktív és naprakész API dokumentációt generál automatikusan a specifikációból, megkönnyítve a más fejlesztők általi használatot és integrációt.
* Kódgenerálás: Képes szerver oldali kódvázt (server stubs) és kliens oldali SDK-kat (client SDKs) generálni különböző programozási nyelvekhez, felgyorsítva a fejlesztést.
* Integrációk: Zökkenőmentesen integrálható más fejlesztői eszközökkel és rendszerekkel, például GitHub, GitLab, Bitbucket, CI/CD folyamatok (folyamatos integráció/folyamatos szállítás) és egyéb API menedzsment eszközök.
* Központi tárolás: Egyetlen, központosított katalógust biztosít az összes API definíció számára egy szervezeten belül, elősegítve a következetességet és az API-k újrafelhasználását.

Összefoglalva, a SwaggerHub egy átfogó platform, amely az API-fejlesztési munkafolyamatot optimalizálja, és központi csomópontként szolgál a csapatok számára az API-k hatékonyabb építéséhez és kezeléséhez. 

**Hogyan használjuk a SwaggerHub-ot az M2M-ben?**

Ezen az oldalon az OpenAPI szabvány szerinti interfész leíró fájlok találhatóak meg egy vizualizált formában. Itt M2M API-nként lehet megnézni az összes lehetséges szolgáltatás végpontot, az azokra kapható lehetséges válaszokkal, request-response struktúrát minta üzenetekkel és a validációkat. Lehetőség van kliens SDK-t is letölteni különböző platformokra, amivel a kliens szoftverek API hívás vázát lehet könnyen megvalósítani.

# Postman

**Hozzáférés**: https://www.postman.com/ 

**Mi az a Postman?**

A Postman egy rendkívül népszerű, átfogó API (alkalmazásprogramozási felület) platform, amelyet az API-k fejlesztésének, tesztelésének, dokumentálásának és kezelésének egyszerűsítésére terveztek. Eredetileg egy egyszerű Chrome-bővítményként indult, de mára teljes értékű asztali alkalmazássá (Windows, macOS, Linux rendszerekre egyaránt elérhető) és webes platformmá nőtte ki magát.

Fő funkciója, hogy egy felhasználóbarát, grafikus felületet biztosít az API-kkal való interakcióhoz, elsősorban HTTP kérések küldéséhez és a válaszok elemzéséhez. 

**Hogyan használjuk a Postman-t az M2M-ben?**

Az M2M GitHub [sample mappában](https://github.com/nav-gov-hu/M2M/tree/main/sample) találhatóak meg a hozzákapcsolódó fájlok. Ezek segítségével a Postman nevű API tesztelő programba importálható egy komplett projekt, amivel funkciócsoportok szerint végig lehet tesztelni az összes API hívást. A könyvtár tartalmaz tesztfájlokat és teszt adózókat is. Főleg a tesztkörnyezet használatára van kihegyezve. A regisztrációkor megkapott adatokat könnyen be lehet állítani változókba a könnyű authentikáció végett. Ennek segítségével a fejlesztők végignézhetik a teljes folyamatot és API hívásonként megnézhetik, hogy mit hogyan kell összerakni és tudnak kísérletezni az egyes validációs hibákkal. 


***

_(Ennek a szócikknek az összeállításához mesterséges intelligenciát is használtunk.)_

