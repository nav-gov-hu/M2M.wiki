# Bizonylathoz csatolt fájlok feltöltése

**A bizonylatokhoz csatolandó, jellemzően (de nem feltétlenül) bináris fájlokat (pl. pdf állományok) az M2M fájltároló szolgáltatással, a normál API hívásról elkülönítve kell az M2M szolgáltatásba feltölteni. A csatolt fájlok bizonylat XML-be vagy a bizonylat beküldési API hívásba való közvetlen betöltése nem lehetséges, kizárólag ez a mechanizmus használható! A fájltároló szolgáltatás működése az új bizonylat API esetében is azonos lesz a korábbi működéssel.**

Az alábbi leírás csak áttekintő jellegű, a szolgáltatások részletes leírása a [Swaggerhub](https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common/1.1)-on, illetve a GitHub-on elérhető [dokumentációban ](https://github.com/nav-gov-hu/M2M/tree/main/docs/spec)található.

A fájltároló szolgáltatás működési elve rendkívül egyszerű:

1. Az állományt az erre célra létrehozott [filestoreUploadService](https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common/1.1) (File.addFile) szolgáltatással feltöltjük egy ideiglenes tárolóba. 
1. A feltöltött állomány a szolgáltatásban egy egyedi azonosítót kap, amit a feltöltés válaszüzenetében megkapunk.
1. A tényleges bizonylat beadáskor így a fájlt magát már nem kell a bizonylathoz csatolnunk, mindössze a visszakapott azonosítót kell az üzenetbe elhelyezni.
1. A fájl a rá hivatkozó bizonylat beadásakor kerül át a tartós tárba.  
A teljes folyamatot mutatja be a következő ábra:

![Bizonylathoz csatolt fájlok feltöltése, folyamatábra](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/folyamatabra.png)

A fájltároló elvégzi a feltöltött állományok vírusellenőrzését is; amennyiben ez gyorsan meg tud történni, erről azonnal visszajelzést ad a válaszban, ha nem, akkor az eredményét a [filestoreDownloadService ](https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common/1.1)(File.getFileStatus) szolgáltatással elkérhetjük. Fontos, hogy a sikeres (és negatív) vírusellenőrzés a fájl bizonylatban való felhasználásának előfeltétele; ugyanakkor a vírusellenőrzés a rendszer magas terhelése mellett - a művelet természetéből adódóan - a szokásosnál hosszabb időt vehet igénybe. Ezért határidőhöz közeli bizonylat beadás esetén javasoljuk, hogy a csatolt fájlokat már valamivel korábban töltsék fel, hogy elkerülhető legyen a vírusellenőrzés esetleges elhúzódásából adódó határidő sértés.  

A fájlokat az ideiglenes tárolóban NAV csak rövid ideig őrzi; amennyiben a feltöltött fájlra nem hivatkozik egy bizonylat sem, akkor azok visszaállíthatatlanul törlésre kerülnek. (A megőrzési idő változhat, jellemzően néhány óra, a normál folyamatok szerinti felhasználásra bőven elegendő. Az adott fájlra vonatkozó konkrét megőrzési idő egyébként visszakérhető szintén a getFileStatus művelettel.) Természetesen a tartós tárba áthelyezett fájlokat ez nem érinti.

**A fájltároló szolgáltatásai csak RESTful interfészen érhetők el, mivel SOAP interfészen való megvalósításuk fölöslegesen összetett lenne.**  

> [!NOTE]
> Megjegyzés: az M2M fájltároló szolgáltatás a Claim Check tervezési mintát valósítja meg, ezért egyes dokumentációkban Claim Check (vagy Claim Check Storage) néven hivatkozunk rá! A Claim Check tervezési mintáról egy leírás elérhető [itt](https://learn.microsoft.com/en-us/azure/architecture/patterns/claim-check).