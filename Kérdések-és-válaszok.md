Ezen az oldalon a felénk feltett azon, M2M-mel kapcsolatos kérdéseket és rájuk adott válaszokat mutatunk be, melyek általános érdeklődésre tarthatnak számot. 
***



_Létezik olyan kész M2M küldő megoldás, ami a bevallást a megfelelő regisztrációs paraméterek megadása és a küldendő xml betallózása után elküldi?_

Az M2M kifejezetten programozói eszköz, melyhez az ügyviteli programok e célból elvégzett továbbfejlesztés után közvetlenül, további szoftverkomponensek használata nélkül tudnak csatlakozni, és előzetesen regisztrált magánszemély vagy szervezet nevében eljárni. Az M2M kifejezetten erre a célra került létrehozásra és továbbfejlesztésre. Ebből fakadóan a NAV telepíthető M2M kliens szoftvert nem készít. A kézi jellegű nyomtatvány beadásra az ONYA használatát javasoljuk. 

***



_Hogyan tudok fejlesztő cégként olyan nyomtatványt tesztelni, ami [az ONYÁ-n] nem jelenik meg nálam, például mert speciális (pl. fémkereskedelmi) engedély szükséges a beadásához?_

Az M2M tesztrendszerben bármilyen nyomtatvány beküldése tesztelhető, használatához nem szükséges speciális (pl. fémkereskedelmi vagy egyéb) engedély, így a tesztelést ott az informatikai cégek minden további nélkül elvégezhetik.

***



_A SOAP API fog-e külön műveletet biztosítani a csatolmányok fájl tárolóba való feltöltésére, vagy a fájl feltöltésre alkalmas REST API-t (NavM2mCommon/FilestoreUploadService) kell erre használni?_

A SOAP API-n nem kerül fájlfeltöltés művelet kialakításra, mivel úgy látjuk, hogy a NavM2mCommon/FilestoreUploadService használatához képest jelentősen bonyolultabb és nehézkesebb megvalósítást igényelne mind a kliens mind a szerver oldalán (pl. multipart kialakítás), számottevő előnyt ugyanakkor nem jelentene senkinek. Úgyhogy SOAP használata esetén is a fájlfeltöltést a RESTful végponton keresztül kell elvégezni. Ugyanakkor a jövőben fejlesztett API-kon (pl. az új bizonylat API-n is) a fájlfeltöltés szerepe marginális lesz, ténylegesen csak csatolt fájlok esetén lesz használatban. 

***



_Ha cégem saját célra fejlesztene olyan alkalmazást, amely a NAV M2M-hez kapcsolódik, a kliens program regisztrációját elvégezhetjük-e, vagy ezt csak szoftverfejlesztő cég végezheti el?_

A kliens program regisztrációja nincs valamilyen konkrét tevékenységi körhöz kötve, azt elvégezheti bármilyen szervezet.
***


_A teszt rendszerben milyenbizonylatok tölthetők fel?_

A teszt rendszerben ugyanazok a bizonlyatok tölthetők fel, mint az éles rendszerben.
***


_Hogyan tudom a teszt rendszeren tesztelni a felhasználó aktiválási folyamatot? Minden sikeres vagy sikertelen aktiválás után új regisztráció szükséges?_

A teszt rendszerben a Nonce egyszeri beváltására, valamint a Nonce 72 órán belüli beváltására való korlátozások nem érvényesek, így egy regisztráció tetszőlegesen sokszor aktiválható.  