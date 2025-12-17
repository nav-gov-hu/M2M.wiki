**Ez a szócikk a NAV által fejlesztett új bizonylat API M2M szolgáltatásról szól, mely a 2026-os év során lesz elérhető, az M2M 4.0 verzióval!**

> [!CAUTION]
> Kérjük vegyék figyelembe, hogy ennek a wiki szócikkek az írásakor a bemutatott megoldások részben tervezési, részben fejlesztési szakaszban járnak, ezért előfordulhat, hogy valami nem pontosan az itt leírtak szerint valósul meg! Természetesen a tervezés és fejlesztés előre haladásával az információkat folyamatosan frissítjük!

# Tervezési, felkészülési információk

## Az új bizonylat API szükségessége
Az ÁNYK kivezetésből következően azon szervezeteknek, akik eddig az ÁNYK-t a folyamataik különböző mértékű automatizálásában használták, várhatóan megnő az igényük arra, hogy legyen lehetséges az ügyviteli rendszereik és a NAV közötti közvetlen gépi kommunikáció, a különböző bizonylatok közvetlen, gép-gép közötti beadása. Erre már ma is van lehetőség a NAV M2M Document szolgáltatáson keresztül;  ugyanakkor jelenleg ezt a szolgáltatást az ügyviteli rendszerek többsége még az ÁNYK-val együtt használják; például az ÁNYK-val "újraszámolt" vagy validált nyomtatványt adják be az M2M Document szolgáltatáson keresztül. 

A NAV felismerte, hogy az ügyviteli szoftverekben megvalósuló, a bizonylat előállításhoz és beadáshoz kapcsolódó folyamatok nagyobb automatizálásának egyik gátja maga az ÁNYK által használt formátum, mivel: 

* A formátum túlzottan általános és absztrakt, nem tartalmazza az egyes bizonylat típusok összeállításához szükséges szerkezeti információkat.
* A formátum és a különböző felületeken (pl. ONYA) megjelenített nyomtatványkép között nem lehet magától értetődően kapcsolatot teremteni, ezért a fejlesztési és tesztelési feladatok nagyon nehézkesek. 
* A nyomtatványt leíró sablon ("tem.enyk") állomány bonyolult, nem transzparens a fejlesztők számára. 
* A nyomtatvány számítási és validálási szabályai nem szabványos nyelven vannak megfogalmazva, nehezen értelmezhetőek és feldolgozhatóak.

Ennek oka az, hogy a ma használt "ÁNYK-s" formátum egy "örökölt", eredetileg kizárólag az ÁNYK program által használt formátumra épül, amelynek tervezésekor a fenti szempontok még egyáltalán nem játszottak szerepet. 

Annak érdekében, hogy a fenti hiányosságokat megszűntessük, és az ügyviteli szoftverek számára lehetővé tegyük a magasabb fokú automatizálást, egy új bizonylat API létrehozása mellett döntöttünk.

Az új bizonylat API az M2M 4.0 verziójában lesz elérhető, azonban az alábbiakban (és a hivatkozott további oldalakon) már most, a tervezési és fejlesztési szakaszban igyekszünk minél több információt megosztani a várható kialakításról annak érdekében, hogy az ügyviteli szoftverek fejlesztői felkészülhessenek. Az új bizonylat API ugyanazon műszaki keretek között lesz elérhető, mint a jelenlegi M2M API-k, az M2M megoldás új szolgáltatásaként jelenik majd meg. 

## Az új bizonylat API kialakítási elvei

Az új bizonylat API a következő tervezési elvek mentén kerül létrehozásra:

* A bizonylatok adatszerkezetét
  * transzparens, szabványos, mindenki számára könnyen feldolgozható formátumban kell közzé tenni.
  * úgy kell létrehozni, hogy a fejlesztők és tesztelők számára az könnyen párhuzamba legyen állítható az ONYÁ-n való megjelenéssel
* A bizonylatok ellenőrzési szabályait
  * létre kell hozni és publikálni kell olyan szabványos formában, hogy azokat bármely szoftverfejlesztő egyszerűen implementálhassa.   
  * olyan deklaratív jellegű megoldást kell választani, ami lehetővé teszi az ügyviteli szoftverek oldalán a módosítások azonnali (vagy gyors) érvényesítését, lehetőleg programozási munka nélkül is.  
  * úgy kell megalkotni, hogy azok lefuttatásával a beküldés előtt az ügyvitlei szoftver meggyőződhessen arról, hogy a bizonylatot a NAV nagy valószínűséggel be fogja fogadni. 
* Törekedni kell továbbá arra, hogy a publikált adatszerkezet és szabályrendszer alapján az ügyviteli programokban lehetséges legyen saját nyomtatvány kitöltő felület implementálása is. 


Ennek érdekében a következő megvalósítási elveket alkottuk meg:

1. Minden bizonylat szerkezete saját, specifikus XSD állományban kerül leírásra. Lásd: [Új bizonylat API: XML formátum](https://github.com/nav-gov-hu/M2M/wiki/%C3%9Aj-bizonylat-API:-XML-form%C3%A1tum) oldalon. 
2. Az XSD állományban leírt adatszerkezet az ésszerű mértékig lehetséges legnagyobb mértékben követi az adott nyomtatvány ONYA rendszerben megjelenő képének felépítését.
3. Az XSD tartalmazza azokat a formátum és szerkezeti szabályokat, melyek az XSD eszköztárával kézenfekvően megoldhatók, például:
    * elemszámosságok,
    * adattípusok,
    * enumeration értékkészletek,
    * értékhatárok,
    * reguláris kifejezésekkel megadott adatformátumok,
    * stb.  
4. Minden bizonylathoz létrehozásra kerül egy ellenőrzési szabályrendszer, mely az XSL szabvány elemeire épül:
    * A fenti XSD-nek megfelelő XML állományon lefuttatható Xpath kifejezések, melyekkel egyes mezők, illetve a köztük levő összefüggések ellenőrizhetők, illetve egyes mezők értéke kalkulálható. Lásd: [Új bizonylat API: XML validáció](https://github.com/nav-gov-hu/M2M/wiki/%C3%9Aj-bizonylat-API:-XML-valid%C3%A1ci%C3%B3) oldalon
    * Opcionálisan a fenti XSD-nek megfelelő XML állományon lefuttatható, az Xpath kifejezésekre épülő XSL transzformációk, melyekkel a nyomtatvány egészét érintő összetett ellenőrzések és kalkulációk hajthatók végre.  
5. API létrehozási elvek:
    * A bizonylat beküldés egyszerűsített, egy lépéses folyamatban, egy új (RESTful illetve SOAP) műveleten keresztül lesz lehetséges. 
         * A bizonylatok beadás előtti előzetes ellenőrzésére tehát nem a beadás folyamatában, hanem attól elválasztva lesz lehetőség. 
    * A bizonylat adattartalma a Document API-tól eltérően magában az üzenetben, kerül a NAV-nak átadásra, nem szükséges előzetesen a filestoreUploadService-en ([Swaggerhub link](https://app.swaggerhub.com/apis-docs/NAVGOVHU/m2m_common/1.1#/FilestoreUploadService/addFile)) feltölteni. 
    * A bizonylat tartalmak minden esetben XML formában kerülnek majd átadásra, RESTful esetben előre láthatólag multipart üzenetben
    * A bizonylathoz kapcsolódó csatolmányokat (pl. pdf állományok) fel kell tölteni a filestoreUploadService-en, és az azonosítóik kerülnek az üzenetbe. 

## Felkészülés az új bizonylat API-ra
Annak érdekében, hogy az új bizonylat API megjelenésekor annak alkalmazására már minél jobban fel legyen készülve, az ügyviteli szoftverek fejlesztői számára a következő előkészületeket javasoljuk mindenképpen:

1. A kliensprogram regisztráció elvégzése a NAV Ügyfélportálon 
2. A NAV M2M common csomagban található műveletek kliens oldali megvalósítása ([Swaggerhub link](https://app.swaggerhub.com/apis-docs/NAVGOVHU/m2m_common/1.1))  
    * A felhasználói regisztrációhoz kapcsolódó aktiválási folyamat kifejlesztése
    * Az M2M műszaki dokumentáció szerinti token kezelés megvalósítása 
    * Fájl feltöltés/letöltés megvalósítása
3. A [Kliensprogram működési elvárások](https://github.com/nav-gov-hu/M2M/wiki/Kliensprogram-m%C5%B1k%C3%B6d%C3%A9si-elv%C3%A1r%C3%A1sok) oldalon leírt működési feltételek megvalósítása, különösen (de nem kizárólag):
    * A titkok kezelésére/tárolásásra vonatkozó előírások
    * A szükséges felhasználói felületek (vagy eszközök) kialakítása 

A fentiek mellett célszerű lehet valamely már elérhető művelet (adózó 1.0-ban, vagy document 1.2-ben) legalább teszt szintű megvalósítása. 

## Az új bizonylat API működésbe helyezésének várható időpontja
Az új bizonylat API tesztrendszeri működése 2026. II. negyedév végén várható.

Az új bizonylat API éles rendszeri működése 2026. III. negyedév során várható. 

A pontos dátumokról jelzést fogunk kiadni.  

## A Document API nem kerül megszűntetésre
Az új bizonylat API megjelenésével a Document API nem kerül automatikusan megszűntetésre, tehát akik kifejlesztették annak használatát, azok továbbra is meg tudják ezt tenni. Azonban a jövőben az új bizonylat API-ra való áttérést javasoljuk, mivel a Document API már nem kerül továbbfejlesztésre, illetve a jövőben megjelenő nyomtatványok elsősorban az új API-n lesznek támogatottak. A Document API megszűnéséről később, a használati adatok fényében dönthetünk majd, és erről időben tájékoztatást fogunk adni.

# Megvalósítási információk

2025/12/17-én publikálásra került az új bizonylat API egyes műveleteinek előzetes API specifikációja. A publikált API nem végleges munkaközi verzió, azonban szándékunk szerint a közzétett műveletekre vonatkozóan már nagyon közel áll a végleges verzióhoz. A publikált API leírók csak tesztrendszeri végpontot tartalmaznak, de szerveroldali működés még nincs implementálva, a végpont meghívásakor "Not implemented" jellegű üzenettel válaszol.  
