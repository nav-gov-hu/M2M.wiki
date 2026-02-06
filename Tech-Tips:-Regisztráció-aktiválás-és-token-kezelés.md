Ebben a topikban részletesen, lépésről lépésre bemutatásra kerül egy NAV M2M kliensprogram egyik legfontosabb funkciójának, a regisztráció aktiválásnak (és ehhez kapcsolódóan a token kezelésnek) fejlesztése. A minta Java nyelven készült el, és támaszkodik a git-en közzétett minta kódra. 

Kérjük vegyék figyelembe, hogy a bemutatott minta célja nem egy minden részletre kiterjedő megvalósítás, hanem az alapvető működés kialakításának bemutatása. Kérjük, olvassák el figyelmesen a topik végén található _Felelősségkorlátozás_ című részt is, amely fontos információkat tartalmaz!

**Előfeltételek**: alapvető programozási ismeretek (JAVA, Spring tudás előny), REST alapismeretek

**Telepítendő**: [JDK](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html), [Maven](https://maven.apache.org/download.cgi#CurrentMaven)

**Környezeti változók**: JAVA_HOME és a Path-on a maven /bin és %JAVA_HOME%\bin könyvtárakat vegyük fel.

**Nehézség**: kezdő

**Végrehajtási idő**: 30 perc

**Cél**: egy olyan kliens program létrehozása, amivel lehetséges a már regisztrált felhasználóknak access tokent kérni és elvégezni a felhasználó aktiválási feladatot. Az aktiválás közben kapja meg a kliens az aláírókulcs második felét, amire szükség lesz a további API műveletek hívásakor.

**Megjegyzés**: javasoljuk felkészülésként a [Tech Tips: Token kérés és nonce beváltás a SwaggerHub‐on keresztül](https://github.com/nav-gov-hu/M2M/wiki/Tech-Tips:-Token-k%C3%A9r%C3%A9s-%C3%A9s-nonce-bev%C3%A1lt%C3%A1s-a-SwaggerHub%E2%80%90on-kereszt%C3%BCl) 
szócikk olvasását. 

**Forráskód**: [link](https://github.com/nav-gov-hu/M2M/tree/main/sample/java-client-sample)

# Lépések:
## **SwaggerHub [Common interface](https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common) Java Client SDK [letöltése](https://github.com/nav-gov-hu/M2M/wiki/Tech-Tips:-RESTful-kliens-k%C3%B3d-gener%C3%A1l%C3%A1s)**

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/SwaggerHub%20Common%20interface%20Java%20Client%20SDK%20let%C3%B6lt%C3%A9se.png)

Ez az interfész tartalmazza az M2M API alapvető funkcióit, mint pl a token kérés, felhasználó aktiválás (2 lépésben) és a fájl műveletek.

Az itt letöltött állomány egy előrecsomagolt komplett projekt arra, hogy az API szolgáltatásait könnyedén meg lehessen hívni Spring keretrendszer alól.

## **Zip fájl kicsomagolása**

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Zip%20f%C3%A1jl%20kicsomagol%C3%A1sa.png)

Tömörítsük ki a letöltött állományt egy tetszőleges helyre.

## Maven build futtatása

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Maven%20build%20futtat%C3%A1sa.png)

A projekt mappában állva parancssorban futtassuk az _mvn build_ parancsot.

A folyamat végén a fenti sikeres üzenetet kell, hogy lássuk.

Ez a létrejött jar állományokat elhelyezte a lokális maven repository-nkba és így meghivatkozható lesz, mint egy külső függőség más projektben.

Ez kompletten tartalmazza az API híváshoz szükséges minden alapvető funkcionalitást.

## Új projekt generálása

Hozzunk létre egy új alap Spring projektet az alábbi [linken](https://start.spring.io/).

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/%C3%9Aj%20projekt%20gener%C3%A1l%C3%A1sa.png)

Ez fogja használni a korábban letöltött common api client-et.

## Multi modul projekt létrehozása

Hozzunk létre egy új projektet, ami több modult is tartalmaz, jelen esetben a common api client-et és az azt használó m2m client-et.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Multi%20modul%20projekt%20l%C3%A9trehoz%C3%A1sa.png)

Ehhez a minta megtalálható a leírás végi Github linken.

Az így létrejövő projekten futtassuk újra az _mvn install_ parancsot és az alábbi eredményt kell, hogy kapjuk:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Multi%20modul%20projekt%20l%C3%A9trehoz%C3%A1sa_2.png)

## Common api dependency hozzáadása

Az új m2m-client projekthez adjuk hozzá a common api-t, mint új függőség:

```java
<dependency>
    <groupId>[hu.gov](http://hu.gov/).nav</groupId>
    <artifactId>m2m-common-api-client</artifactId>
    <version>1.0.0</version>
    <scope>compile</scope>
</dependency>
```

Ezután felhasználhatóak lesznek a common api funkciói az új projektben.

## ApiConfig fájl létrehozása

Hozzuk létre az alábbi Configuration osztályt és vegyünk fel 2 új Bean-t, amiken keresztül fel tudjuk használni a későbbi service-ben a 2 API-t.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/ApiConfig%20f%C3%A1jl%20l%C3%A9trehoz%C3%A1sa.png)

## Certificate beállítása

A https kommunikáció miatt szükséges egy keystore létrehozása a megbízhatónak tartott tanúsítványok számára.

Ezt a legegyszerűbben úgy lehet megtenni, ha a böngészőből kiexportáljuk az m2m.nav.gov.hu oldal tanúsítványát és azt importáljuk az ingyenes KeyStore Explorer nevű alkalmazásba.

Innen tudjuk jks formátumban exportálni a keystore-t.

A leírás végén található mintaprojekt készen tartalmazza ezt.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Certificate%20be%C3%A1ll%C3%ADt%C3%A1sa.png)

Ha ezzel megvagyunk, akkor a futtatandó alkalmazásnak át kell adni paraméterben, hogy honnan vegye a megbízható kulcsokat.

Ezt a legegyszerűbben a Main class-ban lehet megtenni a lenti módon:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Certificate%20be%C3%A1ll%C3%ADt%C3%A1sa_2.png)

## User paraméterek beolvasása

Hozzunk létre egy új properties fájlt, amiben a tesztkörnyezet regisztrációkor kapott adatokat rögzítjük.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/User%20param%C3%A9terek%20beolvas%C3%A1sa.png)

Ezeket az értékeket fogjuk használni a token kérésnél és az aláírás generálásnál, ezért hozzunk létre egy új Service-t és adjuk át a fenti paramétereket.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/User%20param%C3%A9terek%20beolvas%C3%A1sa_2.png)

## Bejelentkezés meghívása

A bejelentkezés folyamaton keresztül egy access token-t kap vissza a hívó kliens, ezzel tudja hitelesíteni magát a további API hívások során.

Ezt a createToken végponton keresztül lehet megtenni, amihez szükséges egy request payload és 2 header paraméter.

A messageId kötelezően töltendő minden üzenetben, a correlationId nem kötelező. Ez a további hívásokra is igaz lesz minden esetben.

Az M2mApiService elejére injektáljuk be a szükséges API-kat:

```java
    @Autowired
    TokenServiceApi tokenServiceApi;
    @Autowired
    UserregistrationServiceApi userregistrationServiceApi;

```

Utána hozzuk létre a login metódust:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Bejelentkez%C3%A9s%20megh%C3%ADv%C3%A1sa.png)

## Első futtatás és eredmény

A megírt service futtatását a Main class-ba fogjuk integrálni, így minden futtatáskor egyszer fog lefutni.

Ehhez készítsünk az M2mApiService-be egy új publikus metódust, ami a belépési pont lesz:


```java
public void start() {
        login();
    }
```

Ezt pedig a Main class-ból hívjuk meg:

```java
public static void main(String[] args) throws Exception {
        ApplicationContext applicationContext = SpringApplication.run(DemoApplication.class, args);
        M2mApiService service = applicationContext.getBean(M2mApiService.class);
        service.start();
    }
```

A futtatáshoz először buildeljük le újra az alkalmazást az mvn install paranccsal és a target mappában létrejött jar file-t indítsuk el az alábbi paranccsal:

```java
java -jar m2m-client-1.0.0.jar
```

Ha minden jól ment, akkor az alábbi eredményt kell, hogy kapjuk:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Els%C5%91%20futtat%C3%A1s%20%C3%A9s%20eredm%C3%A9ny.png)

## Nonce beváltása

A felhasználó aktiválás első lépése a nonce (egyszer használatos kód) beváltás, aminek eredményeként visszakapjuk az aláírókulcs második felét.

Hozzunk létre egy új metódust, amit meghívunk a start függvényből.

Ennek hívásakor már használni kell az előző lépésben kapott token-t, ezért azt egy osztály szintű változóban tároljuk és használjuk újra.

A swagger által generált kliensnek meg kell adni, hogy milyen authentikációt használunk (bearerAuth) és egy példányosított OAuth objektumon keresztül beállítjuk a token-t.

Ezután összeállítjuk a request-et a nonce beállításával és meghívjuk a redeemNonce szolgáltatást.

Az eredményt kilogoljuk és lementjük az aláírókulcs második felét egy osztályváltozóba.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Nonce%20bev%C3%A1lt%C3%A1sa.png)


## Aláírás generálás

A felhasználó aktiválás következő lépésében szükséges lesz az első aláírás generálásra, ezért létrehozunk erre egy külön függvényt, amit majd a későbbi API hívásoknál is újra fogunk használni.

Ennek a részletes leírása az M2M Interfész [specifikáció ](https://github.com/nav-gov-hu/M2M/blob/main/docs/spec/M2M%20%C3%A1ltal%C3%A1nos%20interf%C3%A9sz%20specifik%C3%A1ci%C3%B3%200.4.docx)5.1.1 Aláírás fejezetében olvasható.

A messageId az API hívás header-ben elhelyezett értéke, a baseText pedig műveletfüggő paraméter, ami lehet üres vagy valamilyen üzleti attribútum.

Először összeállítjuk az aláírás alapját képző szövegrészt a lenti módon, fontos, hogy az idő attribútumnak UTC idő szerint kell lennie.

Ezt a String-et utána hasheljük, base64 kódoljuk és nagybetűsítjük.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Al%C3%A1%C3%ADr%C3%A1s%20gener%C3%A1l%C3%A1s.png)

## Felhasználó aktiválás meghívása

Az activateUserRegistration művelet meghívásakor a request payload csak magát az aláírást tartalmazza, ha ez helyes, akkor a válaszban egy megerősítő választ kapunk az aktiválásról.

A felhasználó ezután tudja meghívni a további üzleti funkciókat az M2M-ben. (új token igénylés szükséges előtte)

Az éles környezeten a sikeres aktiválás után a redeemNonce szolgáltatás már nem fogja visszaadni az aláírókulcs második felét.

Tesztkörnyezeten ezzel ellentétben továbbra is meghívható a nonce beváltás, hogy a tesztelést ne akadályozza a korábbi sikeres aktiválás.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Felhaszn%C3%A1l%C3%B3%20aktiv%C3%A1l%C3%A1s%20megh%C3%ADv%C3%A1sa.png)

## Futtatás és eredmény

Egy újabb futtatás után az alábbi eredményt kell, hogy kapjuk:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Futtat%C3%A1s%20%C3%A9s%20eredm%C3%A9ny.png)

## +1 Titkosított adattárolás
Az előző lépésekben nem lett kifejtve, de feltűnhetett, hogy a nonce beváltáskor visszakapott eredmény titkosítva került lementésre.

Ezt minden felhasználói paraméter mentése esetén szükséges megtenni, de a demo alkalmazás könnyű használata érdekében csak ez az egy érték került titkosításra.

JAVA-s alkalmazások esetén kézenfekvő a Jasypt library használata, de természetesen más megoldások is megfelelőek lehetnek.

Ennek használatához vegyük fel az alábbi függőséget a pom.xml fájlba:

```java
<dependency>
            <groupId>com.github.ulisesbocchio</groupId>
            <artifactId>jasypt-spring-boot-starter</artifactId>
            <version>3.0.5</version>
        </dependency>
```

Hozzunk létre egy konfigurációs osztályt:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/Titkos%C3%ADtott%20adatt%C3%A1rol%C3%A1s.png)

Egy minta konfiguráció:

```java
encrypt.secret=random-secret
encrypt.algorithm=PBEWithMD5AndTripleDES
encrypt.iterations=1000
encrypt.pool-size=4
encrypt.provider-name=SunJCE
encrypt.salt-generator=org.jasypt.salt.RandomSaltGenerator
encrypt.output-type=base64
```

Ezek után egyszerűen tudjuk injektálni a  PooledPBEStringEncryptor Bean-t a Service-ünkbe és az encrypt() - decrypt() függvényekkel egyszerűen tudjuk elvégezni az adattikosítást és visszafejtést.

## Felelősségkorlátozás:

* Jelen fejlesztési útmutató egy probléma lehetséges megoldását mutatja be az azt elkészítő fejlesztő nézőpontja szerint, és nem terjednek ki minden lehetséges megoldásra, nem mutatnak be minden lehetséges álláspontot.
* A bemutatott technikák és eszközök alkalmazása, követése nem kötelező, és nem feltétele a NAV M2M interfészek használatának.
* A bemutatott kódok, eszközök és módszerek működéséért és megfelelőségéért semmilyen felelősséget nem vállalunk.
* Jelen útmutató az elkészítését követően nem kerül sem felülvizsgálatra, sem frissítésre, az abban foglaltak elavulhatnak.
* A megfogalmazott információkkal kapcsolatban a tévedés jogát fenntartjuk. 