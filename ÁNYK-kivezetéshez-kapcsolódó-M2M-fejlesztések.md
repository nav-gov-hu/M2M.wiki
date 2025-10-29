Ezen az oldalon összefoglaljuk, hogy az ÁNYK kivezetése kapcsán milyen fejlesztések várhatók az M2M megoldáson, és ezeknek mi a várható ütemezése. 

**Az itt bemutatott M2M fejlesztések 2026 során az M2M 4.0 verzióban lesznek elérhetőek!**

> [!CAUTION]
> Kérjük vegyék figyelembe, hogy ennek a wiki szócikkek az írásakor a bemutatott megoldások részben tervezési, részben fejlesztési szakaszban járnak, ezért előfordulhat, hogy valami nem pontosan az itt leírtak szerint valósul meg! Természetesen a tervezés és fejlesztés előre haladásával az információkat folyamatosan frissítjük!

**Az ÁNYK kivezetésének jogszabályban rögzített véghatárideje: 2026.12.31. Ez után az időpont után az ÁNYK elektronikus ügyintézés során nem lesz használható.** 

Az ÁNYK kivezetése miatti M2M fejlesztések célja elsősorban az, hogy alternatívát nyújtsunk azokra a használati esetekre, mikor az ÁNYK-t ügyviteli programból megszólítva (tipikusan, de nem kizárólag: "parancssori" működés), vagy más módon integrálva használják. A fejlesztésekkel a célunk nem egyszerűen a létező ÁNYK működés kiváltása, hanem korszerűbb, magasabb értéket biztosító funkciók biztosítása, melyek révén az adózók oldalán a folyamatok automatizálása és az adatszolgáltatás minősége magasabb szintre emelhető. Az M2M továbbfejlesztései ennek megfelelően elsősorban a következő területeket célozzák:

* Bizonylatok _ügyviteli programokban való egyszerűbb előállíthatóságának_ biztosítása.
* Bizonylatok _ügyviteli programban való ellenőrzésének_ lehetővé tétele, magasabb kontroll biztosítása azáltal, hogy beadás előtt meggyőződhetünk a bizonylat megfelelőségéről.
* Bizonylatok megjelenítésére és szerkesztésére szolgáló _felhasználói felületek ügyviteli programokban való kialakításának_ támogatása.
* Bizonylatokon végzett _valós idejű ellenőrzések_ kialakítása.
* Bizonylatokhoz kapcsolódó adózó és adóhatóság közötti _technológiai folyamatok automatizálása, gyorsítása_.

# Tervezett fejlesztések
Az ÁNYK kivezetés kapcsán címszavakban összefoglalva a következő M2M fejlesztéseket tervezzük elvégezni:

* **Új Bizonylat API kialakítása**: a jelenlegi "ÁNYK-s formátumnál" sokkal átláthatóbb és egyszerűbben kezelhető bizonylat formátumokon alapuló új API kialakítása (a meglévő Document API mellett, nem helyett). További információ:
  * [Új bizonylat API](https://github.com/nav-gov-hu/M2M/wiki/%C3%9Aj-bizonylat-API)
  * [Új bizonylat API XML formátum](https://github.com/nav-gov-hu/M2M/wiki/%C3%9Aj-bizonylat-API:-XML-form%C3%A1tum)
* **Bizonylat szabályrendszer publikálása:** közvetlen gépi felhasználásra alkalmas formában publikáljuk az elkészített bizonylatok ellenőrzését lehetővé tevő szabályrendszert.
  * [Új bizonylat API: XML validáció](https://github.com/nav-gov-hu/M2M/wiki/%C3%9Aj-bizonylat-API:-XML-valid%C3%A1ci%C3%B3)  
* **Bizonylat megjelenítés támogatása**: olyan információk publikálása, melyek megkönnyítik, hogy az ügyviteli szoftverekben bizonylat megjelenítő/szerkesztő felhasználói felületeket fejlesszenek ki. 
* **Online bizonylat megjelenítés és validáció:** API hívással inicializálható "ONYA-szerű" webes UI kialakítása annak érdekében, hogy az ügyviteli program kezdeményezhesse bizonylatok megjelenítését, validációját. 

Úgy véljük, az M2M fenti fejlesztéseinek elvégzése segítséget fog nyújtani az ügyviteli szoftverek fejlesztőinek abban, hogy az ÁNYK kiesésével a rendszereik által kezelt folyamatokban keletkező funkcionális réseket áthidalják és egy korszerűbb és praktikusabb, magasabb fokon automatizált megoldást alakíthassanak ki

# Fő fejlesztési mérföldkövek
Az ÁNYK kiváltás kapcsán végzett M2M továbbfejlesztések fő mérföldkövei (tervezet):

* **2025/10/30: Műszaki segédletek közzététele**, amely segítséget nyújt az érintett szervezeteknek az előttük álló időszakra és – elsősorban – az informatikai felkészülésre. (M2M wiki indulása)
* **2026. január: Példaprogramok** és olyan részletesebb műszaki segédletek közzététele, melyek egyes konkrét fejlesztési feladatok végrehajtásában nyújtanak segítséget.  
* **2026. február: Műszaki minták közzététele:** Egyes kiválasztott nyomtatványok adatszerkezeteinek és részleges ellenőrzési szabályainak új formátumban való, véglegeshez közeli állapotú publikálása. Célja a fejlesztők felkészülésének, illetve a fejlesztések megkezdésének támogatása.
* **2026/05/31: XSD és szabályrendszer közzététele** végleges formában, a NAV által priorizált (nagy számú) nyomtatványok esetében.
* **2026/06/30: M2M új bizonylat API tesztkörnyezet** indítása, ahol a szoftverfejlesztők tesztelhetik az új bizonylat API-ra és a kapcsolódó szolgáltatásokra épülő fejlesztéseiket.   
* **2026/08/31: Új bizonylat API élesítése.**
* **2027/01/01: ÁNYK bizonylat beadás leállítása.**