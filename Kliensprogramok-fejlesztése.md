**Ezen az oldalon az M2M kliensprogramok fejlesztéséhez kapcsolódó információkat osztjuk meg.**

Az M2M kliensprogramok alatt azokat az alkalmazásokat értjük, melyek a NAV M2M interfészekhez kapcsolódnak. A gyakorlatban az M2M kliensprogram azon ügyviteli (pl. ERP) szoftverek része lesz, melyekben a szoftverfejlesztő a kapcsolódást kialakította; emellett lehetnek olyan "gateway" jellegű alkalmazások is, melyek összekötik az ügyviteli szoftvereket a NAV M2M-mel (az ügyviteli szoftverek által előállított/átadott információt továbbítják az M2M-re, a válaszokat pedig visszaadják). 

**A NAV M2M interfészekre való kapcsolódás műszaki feltétele, hogy a kapcsolódni kívánó fél (adózó, adótanácsadó, stb.) rendelkezzen az ügyviteli szoftveréhez kapcsolódó M2M kliensprogrammal.**

Az M2M kliensprogramoknak az ÁNYK kiváltáshoz kapcsolódóan minimálisan a következő funkcionalitással kell rendelkezniük:

* Regisztráció aktiválási folyamat támogatása
* Token (munkamenet) kezelés megvalósítása
* Fájlfeltöltés megvalósítása
* Bizonylatkezelési funkciók:
  * Bizonylat NAV által definiált XSD formátumban való előállítása (ügyviteli rendszerből származó adatok alapján)
  * Bizonylat XML szerkezeti ellenőrzése (XSD validáció)
  * Bizonylat logikai ellenőrzése (NAV által közzétett szabályok lefuttatása)
  * Bizonylat beadása M2M-en keresztül
  * Szinkron vagy aszinkron válasz fogadása 
  * Hibák lekezelése

Az M2M kliensprogramok ezen kívül elláthatnak természetesen bővebb, kiterjesztett funkcionalitást is, melyek lehetnek általánosak, vagy egy ügyviteli programhoz szorosabban kötődőek (pl. bizonylat nyomtatás, bizonylat megjelenítés, jóváhagyási és beadási munkafolyamat kezelése, stb.)

**A NAV kész, általánosan felhasználható M2M kliensprogramot nem tesz közzé.** Ennek oka, hogy az M2M kifejezetten az ügyviteli programok és a NAV feldolgozó rendszerei közötti **közvetlen kapcsolatot** szolgálják, ahol a kialakítás logikája az ügyviteli program működési logikájához illeszkedhet. Egy "általános" kliensprogram kialakítása ezt a célt nem szolgálná. A NAV ugyanakkor olyan termékeket tesz közzé, melyek a kliensprogramok fejlesztését nagyban megkönnyítik, számos fejlesztési feladatot deklaratív megoldásúvá egyszerűsítenek.

**M2M kliensprogram hiányában az adózók az ONYA funkcióit tudják bizonylat beadásra használni, ahol lehetőség van a bizonylatok manuális kitöltése mellett (az ügyviteli programból kiexportált) XML állomány importálásra is.**

A kliensprogramok feladatairól és fejlesztéséről a 2026. január 27-én tartott Adókerekasztalon a következő előadás került bemutatásra:

[Adókerekasztal ppt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/ad%C3%B3kerekasztal%202026.pdf)

Az alábbiakban az M2M kliensprogramok fejlesztését, kialakítását támogató információkat teszünk közzé. 

# Kódminták
Az M2M kliensprogram megvalósítást segítő mintakódok kerülnek itt közzétételre. 

A [Tech Tips: Regisztráció aktiválás és token kezelés](https://github.com/nav-gov-hu/M2M/wiki/Tech-Tips:-Regisztr%C3%A1ci%C3%B3-aktiv%C3%A1l%C3%A1s-%C3%A9s-token-kezel%C3%A9s) wiki oldalon került bemutatásra az első kódminta, amivel a frissen regisztrált felhasználó tudja aktiválni az M2M használatát.

Ehhez a forráskód felkerült a Github /sample mappába.


További kódmintákat is publikálunk hamarosan...

# Coding Tutorial
Az M2M kliensprogram egyes funkcióigoz / megoldásaihoz kapcsolódó kódolási segédletek, videós formában. 

Coming soon...