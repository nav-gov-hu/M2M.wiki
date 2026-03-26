Ebben a topikban részletesen bemutatásra kerül az ÁNYK kiváltás projekt kapcsán létrejövő új Bizonylat API használata a pénzmosás elleni nyomtatványon (PMT25) keresztül. A minta Java nyelven készült el, és tartalmazza a git-en közzétett mintakódot. 

Kérjük vegyék figyelembe, hogy a bemutatott minta célja nem egy minden részletre kiterjedő megvalósítás, hanem az alapvető működés kialakításának bemutatása. Kérjük, olvassák el figyelmesen a topik végén található _Felelősségkorlátozás_ című részt is, amely fontos információkat tartalmaz!


**Előfeltételek**: alapvető programozási ismeretek (JAVA, Spring tudás előny), REST alapismeretek, XML alapismeretek ([XSLT](https://www.w3schools.com/xml/xsl_intro.asp), [XPATH](https://www.w3schools.com/xml/xpath_intro.asp))

**Telepítendő**: [JDK](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html), [Maven](https://maven.apache.org/download.cgi#CurrentMaven)

**Környezeti változók**: JAVA_HOME és a Path-on a maven /bin és %JAVA_HOME%\bin könyvtárakat vegyük fel.

**Nehézség**: közép

**Végrehajtási idő**: 45 perc

**Cél**: egy olyan kliens program létrehozása, amivel lehetséges a saját adatforrásból történő bizonylat XML fájl előállítása, helybeni validációja és a NAV felé beküldése.

**Megjegyzés**: az alábbi leírás a [Tech Tips: Regisztráció aktiválás és token kezelés](https://github.com/nav-gov-hu/M2M/wiki/Tech-Tips:-Regisztr%C3%A1ci%C3%B3-aktiv%C3%A1l%C3%A1s-%C3%A9s-token-kezel%C3%A9s) folytatása, az abban elkészített funkciókat viszi tovább, ezért erősen ajánlott az átolvasása kezdés előtt. 

**Forráskód**: [link](https://github.com/nav-gov-hu/M2M/tree/main/sample/java-client-sample)

**Lépések**:

# Bizonylat XML generálása saját forrás XML alapján XSL transzformációval (ELMDIJ)

Az első módszer, amivel újfajta NAV bizonylat xml kerül előállításra az az XSL (Extensible Stylesheet Language) transzformációval történik meg.

A jelen példa az ELMDIJ nyomtatványon keresztül mutatja be a működést, mert ennek összetettségével még viszonylag jól áttekinthető a transzformáció menete. (Ennek a nyomtatványnak az új bizonylat API-n keresztüli beküldésére csak később lesz lehetőség, ezért az ez utáni példákban már a PMT25 fog szerepelni.)

Előzetesen érdemes megismerkedni az XSLT működésével, mert a JAVA kód a transzformációhoz elég egyszerű, a logika lényegi része az XSLT fájlban van.

Van egy forrás fájlunk (ELMDIJ_source.xml) és transzformációs fájl (ELMDIJ_source_generator.xslt) ennek a kettőnek a kombinációjából fog előállni a beküldhető NAV xml.

A transzformációhoz a szabványos JAVA TransformerFactory van használva, amivel XPATH 1.0 szabvány szerinti transzformációkat lehet végrehajtani.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20saj%C3%A1t%20forr%C3%A1s%20XML%20alapj%C3%A1n%20XSL%20transzform%C3%A1ci%C3%B3val%20(ELMDIJ)1.png)

A forrás xml egy bármilyen egyedi xml lehet:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20saj%C3%A1t%20forr%C3%A1s%20XML%20alapj%C3%A1n%20XSL%20transzform%C3%A1ci%C3%B3val%20(ELMDIJ)2.png)

A transzformációs fájl az Altova [MapForce](https://www.altova.com/mapforce) nevű szoftverével készült, amiből ingyenesen egy 30 napos verzió használható.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20saj%C3%A1t%20forr%C3%A1s%20XML%20alapj%C3%A1n%20XSL%20transzform%C3%A1ci%C3%B3val%20(ELMDIJ)3.png)

Futtatás után az új bizonylat formátumú xml áll elő:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20saj%C3%A1t%20forr%C3%A1s%20XML%20alapj%C3%A1n%20XSL%20transzform%C3%A1ci%C3%B3val%20(ELMDIJ)4.png)

# Bizonylat XML generálása JAVA objektum alapján (PMT25)

Ebben a lépésben a PMT25-ös bizonylat lesz előállítva a kiadott XSD (xml schema) fájl alapján.

Először a build folyamatban megadjuk az xsd fájlt, hogy a jaxb plugin készítsen belőle JAVA osztályt.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20JAVA%20objektum%20alapj%C3%A1n%20(PMT25)1.png)

Ennek működéséhez szükség van egy jaxb binding fájlra, ami tartalmaz hivatkozásokat dátum adapterekre, amikkel könnyebben lehet adatokat átadni. Ezek itt részletesen nem kerülnek kifejtésre, a forráskódban megtalálhatóak.

A build futtatása után a target mappában létre fog jönni a DocNAVPMT25 osztály, amit utána tudunk példányosítani az service osztályunkban az alábbi módon.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20JAVA%20objektum%20alapj%C3%A1n%20(PMT25)2.png)

A GeneratePMT25.getFormNAVPMT25() egy statikus osztály, ami a bizonylat adatokat tölti ki mintaadatokkal. Ennek a mérete viszonylag nagy a bizonylat adattartalma miatt, ezért ez csak a forráskódban található meg.

A JAVA objektum feltöltése után a JaxbMarshaller-rel lehet előállítani a kész xml-t. Utána a fájl kiírásra és logolásra kerül.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bizonylat%20XML%20gener%C3%A1l%C3%A1sa%20JAVA%20objektum%20alapj%C3%A1n%20(PMT25)3.png)

# Technikai validáció

Ebben a lépésben az előállított xml schema validációja fog megtörténni a JAVA SchemaFactory segítségével.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Technikai%20valid%C3%A1ci%C3%B3.png)

Meg kell adni az ellenőrizendő xml fájl és a struktúrát tartalmazó xsd fájl elérési útját.

Utána a validátor összehasonlítja a 2 fájlt és logolja az eredményt.

# Tartalmi validáció

Az alábbi metódus fogja előállítani azt a hibalistát, amit az ÁNYK is helyben előállított.

Ehhez kerültek publikálásra az XPATH állományok, amik ellenőrzendő mezőnként egy XPATH kifejezést tartalmaznak, amik ha hibát állapítanak meg, akkor hibasoronként előállítja az alábbi információkat:

```xml
<Elem>Field_0HXXXXC043A</Elem>
<RuleId>800</RuleId>
<ErrorCode/>
<Message>A mező kitöltése kötelező! (Hibakód=&lt;800&gt;)</Message>
<Severity>CRITICAL</Severity>
<Path>/Q{https://soap.api.nav.gov.hu/definitions/model/2.0/PEI/NAV_PMT25/v0.1}Doc_NAV_PMT25[1]/Q{}Form_NAV_PMT25[1]/Chain_header/FieldGroup_120325/Field_0HXXXXB002A</Path>
```

Annak érdekében, hogy a hibalista.xml könnyen előállítható legyen ezért készült egy univerzálisan használható XSL transzformáció, ami a nyomtatvány XPATH állománya alapján előállítja a kész hibalista xml-t.

A korábbi xml generálás lépésnél az XSD to JAVA generálásnál látszott, hogy a hibalista.xsd alapján is le lett generálva JAVA osztály, így ezalapján fel tudjuk dolgozni az elkészült állományt és a hibalistától függően meg tudjuk állapítani, hogy tartalmaz-e hibát.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Tartalmi%20valid%C3%A1ci%C3%B3.png)

Futtatás után az alábbi állomány áll elő:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Tartalmi%20valid%C3%A1ci%C3%B32.png)

# Csatolmányok feltöltése és elhelyezése a bizonylatban

A feltöltés előtt inicializálni kell a filestoreUploadServiceApi a tokennel.

A paraméterek között meg kell adni a fájl sha256 hash értékét, az aláírást és a fájlméretet.

A response alapján előállítjuk az Attachment objektumot, amit be lehet csomagolni a bizonylat xml-be.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Csatolm%C3%A1nyok%20felt%C3%B6lt%C3%A9se%20%C3%A9s%20elhelyez%C3%A9se%20a%20bizonylatban1.png)

Elvárt eredmény:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Csatolm%C3%A1nyok%20felt%C3%B6lt%C3%A9se%20%C3%A9s%20elhelyez%C3%A9se%20a%20bizonylatban2.png)

# Kész bizonylat beküldése a NAV felé

A bizonylat beküldéshez le kell tölteni a SwaggerHub-ról a Bizonylat API JAVA klienst és elhelyezni a projektbe új mappába és a pom.xml fájlban felvenni, mint egy újabb multi modul.

Az ApiConfig és token beállítást itt is meg kell tenni, mint korábban.

A requestData összeállításánál base64 formátumban el kell kódolni a legenerált és validált bizonylat xml-t és ezt felhasználva aláírást generálni.

Beküldés után a válaszban visszakapjuk az érkeztetési számot és a befogadási tanúsítványt.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/K%C3%A9sz%20bizonylat%20bek%C3%BCld%C3%A9se%20a%20NAV%20fel%C3%A91.png)

Elvárt eredmény futtatáskor:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/K%C3%A9sz%20bizonylat%20bek%C3%BCld%C3%A9se%20a%20NAV%20fel%C3%A92.png)

# Felelősségkorlátozás

* Jelen fejlesztési útmutató egy probléma lehetséges megoldását mutatja be az azt elkészítő fejlesztő nézőpontja szerint, és nem terjednek ki minden lehetséges megoldásra, nem mutatnak be minden lehetséges álláspontot.
* A bemutatott technikák és eszközök alkalmazása, követése nem kötelező, és nem feltétele a NAV M2M interfészek használatának.
* A bemutatott kódok, eszközök és módszerek működéséért és megfelelőségéért semmilyen felelősséget nem vállalunk.
* Jelen útmutató az elkészítését követően nem kerül sem felülvizsgálatra, sem frissítésre, az abban foglaltak elavulhatnak.
A megfogalmazott információkkal kapcsolatban a tévedés jogát fenntartjuk.