**Ezen az oldalon a felénk feltett azon, M2M-mel kapcsolatos kérdéseket és rájuk adott válaszokat mutatunk be, melyek általános érdeklődésre tarthatnak számot.**



***

# _Létezik olyan kész M2M küldő megoldás, ami a bevallást a megfelelő regisztrációs paraméterek megadása és a küldendő xml betallózása után elküldi?_

Az M2M kifejezetten programozói eszköz, melyhez az ügyviteli programok e célból elvégzett továbbfejlesztés után közvetlenül, további szoftverkomponensek használata nélkül tudnak csatlakozni, és előzetesen regisztrált magánszemély vagy szervezet nevében eljárni. Az M2M kifejezetten erre a célra került létrehozásra és továbbfejlesztésre. Ebből fakadóan a NAV telepíthető M2M kliens szoftvert nem készít. A kézi jellegű nyomtatvány beadásra az ONYA használatát javasoljuk. 

***

# _Hogyan tudok fejlesztő cégként olyan nyomtatványt tesztelni, ami [az ONYÁ-n] nem jelenik meg nálam, például mert speciális (pl. fémkereskedelmi) engedély szükséges a beadásához?_

Az M2M tesztrendszerben bármilyen nyomtatvány beküldése tesztelhető, használatához nem szükséges speciális (pl. fémkereskedelmi vagy egyéb) engedély, így a tesztelést ott az informatikai cégek minden további nélkül elvégezhetik.

***

# _A SOAP API fog-e külön műveletet biztosítani a csatolmányok fájl tárolóba való feltöltésére, vagy a fájl feltöltésre alkalmas REST API-t (NavM2mCommon/FilestoreUploadService) kell erre használni?_

A SOAP API-n nem kerül fájlfeltöltés művelet kialakításra, mivel úgy látjuk, hogy a NavM2mCommon/FilestoreUploadService használatához képest jelentősen bonyolultabb és nehézkesebb megvalósítást igényelne mind a kliens mind a szerver oldalán (pl. multipart kialakítás), számottevő előnyt ugyanakkor nem jelentene senkinek. Úgyhogy SOAP használata esetén is a fájlfeltöltést a RESTful végponton keresztül kell elvégezni. Ugyanakkor a jövőben fejlesztett API-kon (pl. az új bizonylat API-n is) a fájlfeltöltés szerepe marginális lesz, ténylegesen csak csatolt fájlok esetén lesz használatban. 

***

# _Ha cégem saját célra fejlesztene olyan alkalmazást, amely a NAV M2M-hez kapcsolódik, a kliens program regisztrációját elvégezhetjük-e, vagy ezt csak szoftverfejlesztő cég végezheti el?_

A kliens program regisztrációja nincs valamilyen konkrét tevékenységi körhöz kötve, azt elvégezheti bármilyen szervezet.
***

# _A teszt rendszerben milyen bizonylatok tölthetők fel?_

A teszt rendszerben ugyanazok a bizonylatok tölthetők fel, mint az éles rendszerben.
***

# _Hogyan tudom a teszt rendszeren tesztelni a felhasználó aktiválási folyamatot? Minden sikeres vagy sikertelen aktiválás után új regisztráció szükséges?_

A teszt rendszerben a Nonce egyszeri beváltására, valamint a Nonce 72 órán belüli beváltására való korlátozások nem érvényesek, így egy regisztráció tetszőlegesen sokszor aktiválható.  
***

# _Hogyan tudom a teszt rendszeren tesztelni a felhasználó aktiválási folyamatot? Minden sikeres vagy sikertelen aktiválás után új regisztráció szükséges?_

A teszt rendszerben a Nonce egyszeri beváltására, valamint a Nonce 72 órán belüli beváltására való korlátozások nem érvényesek, így egy regisztráció tetszőlegesen sokszor aktiválható.  
***

# _A gépi interfész összes funkciója elérhető REST és SOAP interfészen is?_

Jelenleg az általános funkciók (pl. fájlfeltöltés) csak REST interfészen keresztül érhetők el, míg az egyéb, üzleti jellegű műveltek REST és SOAP interfészen is. 
***

# _Miért nem kaptam üzenetet a tárhelyemre a tesztkörnyezetben elvégzett regisztrációról?_

A tesztrendszerben a felületen jelennek meg a regisztráció során az M2M által visszaadott adatok,  a tárhelyre nem küld üzenetet a rendszer. Az éles rendszerben a regisztráció adatai a felületen nem jelennek meg, a regisztrációt végző tárhelyére lesznek elküldve. 
***

# _Miért nem fogadja el az ÜPO a felhasználó regisztráció során megadott kliens azonosítót?_

Egyik lehetséges ok az, hogy a tesztkörnyezetben regisztrált kliens azonosítóját próbálják megadni az éles rendszerben a felhasználó regisztráció során. Az egyes azonosítók csak azon a rendszeren belül érvényesek, ahol létrejöttek.

Másik ok lehet, ha a felhasználó már regisztrált a kliensre. Egy felhasználónak csak egy érvényes regisztrációja lehet egy időpontban egy kliensre.

Triviális ok lehet, ha a kliens azonosító másolása során lemaradt egy karakter.
***

# _Kötelező beállítani a beküldött bizonylatok verziószámát?_

Igen, a bizonylatverziószám megadása kötelező. Azokat a bizonylatverziókat, amelyek beküldése már nem engedélyezett, vissza fogja utasítani az előellenőrzés.
***

# _Milyen bizonylatok küldhetők be a gépi interfészen keresztül?_

A Document API-n keresztül beküldhetők az ÁNYK-val beadható bizonylatok. Olyan bizonylatok beküldésére is lehetőség van, amelyek ÁNYK-n keresztüli beadhatósága le lett tiltva, és már csak ONYA-n küldhetők be. (Az új bizonylat API-n keresztül várhatóan az ONYÁ-n beadható bizonylatok lesznek beküldhetőek, de ez jelenleg még tervezési-fejlesztési fázisban van.)
***

# _Hová érkeznek a NAV-tól a bizonylatbeküldések nyugtái?_

Bizonyos jogosultságok esetén a nyugták nem a beküldő természetes személy, hanem cég tárhelyre érkeznek. 
***

# _Kik regisztrálhatnak klienst?_

Klienst cég törvényes képviselője regisztrálhat úgy, hogy az ÜPO-ban a cég profiljába lép be. Rajtuk kívül egyéni vállalkozók is regisztrálhatnak.
***

# _Kik regisztrálhatnak felhasználóként?_

Az M2M 1.0-ban csak magán személyek regisztrálhattak felhasználóként. A 2.0-s verzióban bevezettük a szervezeti regisztrációt, amely biztosítja cégek és hivatalok regisztrációját is.
***

# _Hányszor kell regisztrálni könyvelőként?_

Könyvelő magánszemélyként elég-e egy egyszeri regisztrációt elvégezni, és akkor az összes általam képviselt cégnél fogok tudni bevallásokat beküldeni, illetve adatokat lekérdezni, vagy minden egyes meghatalmazó cégemnél egyesével kell a képviselőknek elindítani az M2M regisztrációt?

Ha a megfelelő UJEGYKE meghatalmazások be vannak állítva, akkor elég egyszer regisztrálni.
***

# _Lehetséges egy klienshez több saját felhasználót létrehozni?_

Igen, gond nélkül lehet több felhasználó regisztrációt létrehozni ugyanahhoz a klienshez, csak különböző megnevezéseket kell adni nekik.
***

# _Hogyan érdemes a könyvelőirodáknak regisztrálnia M2M-re?_

A könyvelőirodák esetében érdemes a törvényes képviselőnek a könyvelőiroda (szervezeti) profiljából elvégezni az M2M regisztrációt (API kulcs igénylést). A NAV az M2M regisztrációt követően az M2M felhasználót, azaz a könyvelőirodát azonosítja az API-kulcs alapján, így nincs szükség annak alkalmazottakkal történő megosztására. Az API-kulccsal hitelesített M2M kapcsolat közvetlen összeköttetést biztosít a könyvelőiroda ügyviteli szoftvere és a NAV szervere között. Ebben az esetben csak a képviselt és a képviselő szervezet között fennálló képviseleti kapcsolat ellenőrzésére kerül sor, tehát a könyvelő iroda regisztrációját követően a képviselő szervezet valamennyi, a NAV-hoz bejelentett meghatalmazással képviselt ügyfele vonatkozásában jogosult és képes lesz űrlapokat beküldeni. A beküldött adatokért és az adatlekérdezésekért a könyvelőiroda törvényes képviselője felel.
***

# _Hol jelenthetem be a hibákat? Hol tehetek fel kérdéseket?_

A tesztkörnyezetre vonatkozóan a GitHub-on a Discussion-ök között várjuk a hibajelzéseket és  a kérdéseket : [Discussions](https://github.com/nav-gov-hu/M2M/discussions)

Az éles rendszerrel kapcsolatosan a NAV portálon keresztül küldhetők bejelentések/kérdések: [Levélküldés](https://nav.gov.hu/ugyfeliranytu/keressen_minket/levelkuldes?subjectid=92)

