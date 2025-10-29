**Ez a szócikk a NAV által fejlesztett új bizonylat API M2M szolgáltatásról szól, mely a 2026-os év során lesz elérhető, az M2M 4.0 verzióval!**

> [!CAUTION]
> Kérjük vegyék figyelembe, hogy ennek a wiki szócikkek az írásakor a bemutatott megoldások részben tervezési, részben fejlesztési szakaszban járnak, ezért előfordulhat, hogy valami nem pontosan az itt leírtak szerint valósul meg! Természetesen a tervezés és fejlesztés előre haladásával az információkat folyamatosan frissítjük!

Ezen az oldalon bemutatjuk az új bizonylat API-n alkalmazandó bizonylat XML-ek várható formátumát, és magyarázatokkal látjuk el. A formátum még fejlesztés alatt áll, nem végleges, de folyamatosan frissíteni fogjuk az oldalon!

# Bizonylatok általános szerkezete, meta séma

Az egyes bizonylatok mindegyike saját XML sémát (XSD-t) fog kapni, mely egyedileg és pontosan meghatározza az adott bizonylat szerkezetét. Ennek nyilvánvaló előnyei vannak egy minden bizonylat szerkezetét leírni képes "általános" sémával szemben. 

A könnyebb érthetőség miatt ugyanakkor az egyes XSD-k egységes felépítési elveket követnek, és egy előre meghatározott struktúrákból építkeznek. Így meghatározható egy olyan meta séma, mely egy magasabb szinten, általánosan definiálja az összes bizonylat elvi szerkezetét ("sémák sémája"). A meta séma meghatározása azért is fontos, mert ez nagy segítséget nyújthat a bizonylatok (típustól és verziótól független) tárolását lehetővé tevő általános adatmodellek tervezéséhez is!

Az alábbi tehát egy meta séma, nem konkrét séma. Nem egy konkrét nyomtatványt ír le, hanem a nyomtatványleíró sémák sémák általános szerkezetét írja le. Tehát a konkrét sémákban például nem "Form" elemek lesznek, hanem azt "példányosító" elemek (például: "Form_25T113"), illetve nem Field elemek, hanem például Field_0A0001I00503A.  Így a meta séma segít a nyomtatványleíró sémák általános értelmezésben, például: "_egy form (részbizonylat) alatt mindig blokkok és opcionálisan csatolmányok vannak_" - ez az általános értelmezés minden bizonylat XSD-ben azonos lesz! 

Az alábbiakban bemutatjuk a bizonylat meta sémát, és elmagyarázzuk az egyes szerkezeteket. 

![Bizonylat meta séma](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/bizonylat_metaschema.png)

**A metaséma egyes szerkezeteinek magyarázata:**

* **Document**: minden bizonylat tartalmaz pontosan egy root elemet 
  * neve mindig Doc_{bizonylatazonosító} formájú (pl. Doc_25T113)
  * szerkezetét egy complex type írja le, melynek neve {elemnév}_Type (Pl. Doc_25T113_Type)
  * tartalmaz 1 vagy több Form (részbizonylat) elemet
* **Form**: egy részbizonylatot leíró elem
  * neve mindig Form_{részbizonylat azonosító} formájú (Pl. Form_25T113)
  * szerkezetét egy complex type írja le, melynek neve {elemnév}_Type (Pl. Form_25T113_Type)
  * tartalmaz:
    * 1 vagy több Block (menü) elemet
    * 0, 1 vagy több Attachment (csatolmány típus) elemet
* **Block**: A blokk elemek a részbizonylat ONYÁ-n is megjelenő fa struktúrájú "menü szerkezetét" írják le, amiben 1-1 Block 1-1 menüpontnak felel meg. 
  * neve mindig Block_{egyedi azonosító} formájú (Pl. Block_120001)
  * szerkezetét egy complex type írja le, melynek neve {elemnév}_Type (Pl. Block_120001_Type)
  * mindig tartozik hozzá annotation, amely a menüpont nevét adja meg (pl. "Azonosító adatok")
  * tartalmaz: 
    * 0, 1 vagy több FieldGroup (mezőcsoport) elemet
    * 0, 1 vagy több Chain (lánc) elemet
    * 0, 1 vagy több Block (menü) elemet: a menüpont alá tartozó almenüpontok.
* **FieldGroup**: Mezőcsoport, logikailag összetartozó adatmezők összefogására szolgáló elem
  * neve mindig FieldGroup_{egyedi azonosító} formájú (Pl. FieldGroup_120012)
  * szerkezetét egy complex type írja le, melynek neve {elemnév}_Type (Pl. FieldGroup_120012_Type)
  * mindig tartozik hozzá annotation, amely a mezőcsoport funkcióját adja meg (pl. "Benyújtás indoka")
  * tartalmaz: 1 vagy több Field (adatmező) elemet
* **Field**: adatmező, a bizonylaton szereplő egy konkrét adatot tároló elem
  * neve mindig Field_{egyedi azonosító} formájú (Pl. Field_0A0001C001A)
  * típusa mindig egyszerű típus, amely lehet:
    * xs:string-ből restrictionnel képzett típus (enumeration, pattern, value)
      * Az enumeration típusok az XSD-ben simpleType-ként létrehozásra kerülnek az újrafelhasználhatóság érdekében
    * valamely beépített XSD típus (pl. xs:date, xs:boolean, stb.) 
  * mindig tartozik hozzá annotation, amely a tartalmának magyarázatát adja meg (pl. "Csoportazonosító szám (csopazon)") 
  * tartalma a konkrét bizonylatmezőben megadandó adat, érték
* **Chain**: lánc struktúrát leíró elem, amely egy fejlécből és többször ismétlődő "láncszemekből" áll.  
  * neve mindig Chain_{egyedi azonosító} formájú (Pl. Chain_120222)
  * szerkezetét egy complex type írja le, melynek neve {elemnév}_Type (Pl. Chain_120222_Type)
  * tartalmazhat egy sdgID nevű kötelezően megadandó attribútumot, melynek fixed (rögzített) értéke van (ennek feltűntetése az XML-ben a NAV által végzett feldolgozást támogatja). 
  * tartalma:
    * **Chain_header** elem: a lánc fejlécét tartalmazza (opcionális)
      * a fejléc nem ismétlődik, a lánc csak 1 db fejlécet tartalmazhat
      * tartalmaz 1 vagy több FieldGroup elemet
    * **Chain_elem** elem: a lánc egy "láncszemét" tartalmazza. 
      * egy láncon belül a láncszemek azonos felépítésűek 
      * mindig meg van adva a maximális számosság, tehát hogy legfeljebb hány láncszem lehet az adott láncban
      * tartalmaz: 
        * 0, 1 vagy több FieldGroup elemet
        * 0, 1 vagy több Chain elemet ("láncban lánc")
* **Attachment**: a részbizonylathoz tartozó csatolmány típust megadó elem. A csatolmány a konkrét bizonylathoz mellékletként benyújtott (jellemzően bináris, pl. pdf) fájl. 
  * neve mindig Attachment_{azonosító} formájú (Pl. Attachment_1)
  * típusa mindig common:AttachmentType (egy fájl csatoláshoz szükséges metainformációit leíró adattípus)
  * számossága (hány darab lehet az adott típusú csatolmányból) az elem minOccurs és maxOccurs attribútumában meg van adva.   
  * mindig tartozik hozzá annotation, amely a csatolmány típus magyarázatát és az elfogadott fájl típusokat (kiterjesztéseket) adja meg.  

**A metasémában meghatározott "meta típusok" megjelenése a konkrét XSD-kben**

A bizonylatok tényleges adatszerkezetét meghatározó konkrét XSD-kben az elemeken megjelenik egy hivatkozás az adott adattípus "meta típusára", az elemre helyezett meta:metaType attribútumban. 

Példa:
```XML
<element name="FieldGroup_120062" type="tns:FieldGroup_120062_Type" minOccurs="0" meta:metaType="FieldGroupMetaType">
    <annotation>
        <documentation>Vagyonszerző adatai</documentation>
    </annotation>
</element>
```

A meta:metaType attribútumnak az XSD feldolgozásra vagy validálásra alapértelmezett esetben semmilyen hatása nincs, ez inkább az emberi szemnek szánt, tájékozódást segítő információként jelenik meg a sémában. Mindazonáltal a séma feldolgozás során _építhetünk erre_, például egyedi mapping megoldás kialakításakor.   

**Megjegyzések:**
* Az egyedi azonosítók csak részbizonylat típuson belül egyediek, és a különböző bizonylat típusokban előforduló egyforma azonosítók nem azonos jelentésű elemeket jelölnek!
* Az egyedi azonosítók az ONYA felületen lekérdezhetők! Ld. alább a Mezőazonosítók lekérdezése részben!
* Az Attachment-nél alkalmazott azonosítók nem tartoznak az egyedi azonosítók közé, csak adott attachment listában egyediek. 
* A csatolt állományok fizikailag nem részei a bizonylatnak, azok a fájltárolóra kerülnek feltöltésre, és az onnan visszakapott azonosítót kell megadni az XML-ben. (Ld. filestoreUploadService ([Swaggerhub link](https://app.swaggerhub.com/apis-docs/NAVGOVHU/m2m_common/1.1#/FilestoreUploadService/addFile)))   
* Az egyes elemnevek sajnos nem beszédesek a tartalmukra vonatkozóan, ami főleg a mező és mezőcsoport nevek esetén szembeötlő (pl. Field_0A0001C002A). Ennek az az oka, hogy beszédes neveket adni gyakran nagyon körülményes lenne az összetett szakmai megnevezés miatt; rövidítések esetén az pedig egyediség biztosítása nehéz (és a félreérthetőség veszélye is fennállhat). Mivel egy-egy bizonylattípuson akár több ezer elem is lehet, és több száz aktív bizonylatot kell kezelni, ezt sajnos jelenleg nem látjuk megoldhatónak. Ugyanakkor a mezőkhöz mindig tartozik annotation, ahol a mező tartalmát szövegesen leírjuk (pl. "Bejelentő szolgáltató adószáma"). A jövőre nézve dolgozunk azon, hogy a mező- és mezőcsoport nevek beszédessé tehetők legyenek, reméljük ez addig sem okoz nagyobb kényelmetlenséget a fejlesztés során.

A meta séma állomány metalálható az alábbi konkrét példa XSD állománynál letölthet zip csomagban.

# Konkrét bizonylat XSD példa

Az alábbiakban egy példát mutatunk be, amely a **B400E** nyomtatványból készült.

> [!CAUTION]
> Az alább letölthető XSD séma nem tekinthető véglegesnek vagy késznek! A sémák jelenleg fejlesztés alatt állnak. Az alábbi példa a jelenlegi aktuális ismereteink alapján készült, de még sok minden változhat a sémák végleges verziójának elkészítéséig! A letölthető állomány csak a jobb megértést és a fejlesztők felkészülését szolgálja, nem specifikáció!

A séma ezen munkaközi állapotát azért tesszük itt mégis közzé, hogy az ügyviteli szoftverek fejlesztőinek segítséget nyújtson abban, hogy mire kell készülniük. Bár nincs arra nincs garancia, hogy a B400E nyomtatvány sémája pont így fog kinézni, de arra lehet számítani, hogy a végleges sémák a bemutatotthoz hasonló felépítésűek lesznek.

Fontos az is, hogy ez a séma által alkalmazott névtér definíciók sem véglegesek, és - bár a példa több helyen is a https://soap.api.nav.gov.hu/ alá tartozó névtereket alkalmaz - nem csak soap interfészen, hanem RESTful interfészen is beadható lesz. 

A séma XML editorban való megnyitása esetén jól megfigyelhető, hogy a meta séma hogyan írja le a konkrét séma alapvető szerkezetét. 

A példa séma fájl letölthető a következő hivatkozásról: [NAV_B400E_6_0_20251017.zip](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/NAV_B400E_6_0_20251017.zip)

A példa zip fájl tartalma: B400E nyomtatványt leíró minta XSD állomány, az XSD állomány által használt további XSD állományok.

# Az XSD és az ONYA nyomtatványkép közötti megfeleltetés

Az XSD sémákban használt mezőnevekben (Pl. Field_0A0001E010A) megjelenő mezőazonosítók ("Közös azonosító") az ONYA felületen is lekérdezhetők, több módon is:

* Az ONYA _Felhasználó szintű beállítások_ között a _mezőkód kijelzés_ bekapcsolása esetén a  kitöltés során a mezők fölött tooltip ablakban megjelenő technikai információk között megjelenik a Közös azonosító is.

![mezoinformacio tooltip](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/mezoinformacio_tooltip.png)

* Az ONYA _Fejlesztői eszközök_ között elérhető _Azonosítók nyomtatása_ funkcióban elérhető _Közös azonosító (FID) PDF letöltése_ pedig a nyomtatvány összes mezőjének azonosítóját megmutatja.

![Azonosítók nyomtatása ONYA](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/azonositok_nyomtatasa_onya.png)

Ezen funkciók segítségével az egyes ONYA beviteli mezők és az XSD sémákban definiált elemek egymással könnyen megfeleltethetők.