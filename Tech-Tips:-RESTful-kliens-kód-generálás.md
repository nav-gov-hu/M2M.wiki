# Tech Tips: RESTful kliens kód generálás

Az M2M API projekt oldalán publikált OpenAPI interfész leíró fájlokon keresztül igénybe vehetők a Common, Bizonylat és Adózó szolgáltatások.

Ezek az OpenAPI fájlok elérhetőek a [Github](https://github.com/nav-gov-hu/M2M/tree/main/src/REST)-on és a [SwaggerHub](https://app.swaggerhub.com/search?owner=NAVGOVHU)-on egyaránt. (A Bizonylat és Adózó API-k SOAP interfésszel is rendelkeznek)

## Open API alapú kliens kód generálás
Az OpenAPI leíró fájlok segítségével könnyen lehet kliens oldali segédosztályokat, függvényeket generálni, ami felgyorsítja a fejlesztést és validációs alapot ad a request-response adatstruktúráknak.

Ezt a kódgenerálást többféle módon is meg lehet tenni, az egyik legegyszerűbb, ha a SwaggerHub-ról közvetlenül letöltjük a számunkra kényelmes Client SDK-t:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/tech_tips_swaggerhub_clientsdk.png)


Akinek ismerős a Maven vagy Gradle használata, mert az adott nyelv, amin programozik támogatja ezeket a buildelést támogató eszközöket, akkor itt lehet megtalálni, hogy hogyan kell használni a kódgeneráló plugin-okat:

[Plugins | OpenAPI Generator](https://openapi-generator.tech/docs/plugins)

Ha valaki nem használja a fenti 2 eszközt, akkor itt található egy komplett lista a különböző programnyelvekre elérhető megoldásokról:

[Generators List | OpenAPI Generator](https://openapi-generator.tech/docs/generators/)



**Miért nem publikál a NAV DTO-kat?**

Felmerülhetne, hogy a NAV publikáljon (például) a Maven central repository-ba egy előre generált, felhasználásra kész DTO halmazt. Azonban úgy ítéltük meg, hogy a fejlesztők legszélesebb köre számára azzal tudjuk a legjobb segítséget nyújtani, ha - ahelyett, hogy valamilyen kiválasztott technológiára specifikusan generált osztályokat publikálunk - olyan sztenderd formában tesszük közzé az interfész leírást, hogy ez mindenki számára egyszerűen megoldható legyen. A kliens generálás során egy programnyelv esetén is annyi paraméter változhat, hogy kicsi az esélye, hogy tudnánk olyan kliens kódot (vagy kódokat) publikálni, ami a fejlesztők nagy többsége számára megfelelő, miközben a fent leírt (és számos ehhez hasonló) eszközzel mindenki könnyen a saját igényei szerint tud generálni kliens kódot. (Például csak a java esetén felmerülne, hogy J2E SpringBoot vagy SpringBoot3-as, reactive vagy imperative, milyen java főverzióval szülessen a kód, és még számos kérdés.) Ezt mutatjuk be a fentiekben.