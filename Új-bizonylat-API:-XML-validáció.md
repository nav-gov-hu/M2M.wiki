**Ez a szócikk a NAV által fejlesztett új bizonylat API M2M szolgáltatásról szól, mely a 2026-os év során lesz elérhető, az M2M 4.0 verzióval!**

> [!CAUTION]
> Kérjük vegyék figyelembe, hogy ennek a wiki szócikkek az írásakor a bemutatott megoldások részben tervezési, részben fejlesztési szakaszban járnak, ezért előfordulhat, hogy valami nem pontosan az itt leírtak szerint valósul meg! Természetesen a tervezés és fejlesztés előre haladásával az információkat folyamatosan frissítjük!

Ahhoz, hogy az ügyviteli programok az M2M új bizonylat API-n beküldhető XML állományokat megfelelően jó minőségben elő tudják állítani, szükséges, hogy le tudják futtatni az állományokon azokat az ellenőrző és kalkulációs szabályokat, melyeket ma jellemzően az ÁNYK programmal futtatnak le. 

Ennek érdekében a szabályokat közzé fogjuk tenni gépi futtatásra kész állapotban. 

A szabályok közzététele előre láthatólag a következő módon fog történni:

* A szabályok xpath lekérdező nyelven lesznek megfogalmazva, mely minden elterjedt programnyelvben és platformon lefuttatható
* Az xpath szabályok közvetlenül a nyomtatványt leíró XML állományon lesznek futtathatók. 
* Az xpath szabályok között lesznek:
  * A bizonylat adatainak helyességét megállapító validációs szabályok
  * A bizonylat egyes elemeinek értékét más elemekből kiszámoló kalkulációs szabályok
  * A bizonylat megjelenítését segítő szabályok:
    * A bizonylat egyes elemeinek, blokkjainak megjelenítését/elrejtését vezérlő szabályok
    * A bizonylat egyes elemeinek kalkulációval megállapított értékkészletét kalkuláló szabályok
* Az xpath szabályok mellett publikálni fogjuk a bizonylatok mezőinek függőségi láncait is, vagyis, hogy
  * egyes elemek megváltozása mely más elemek értékét vagy helyességét érintheti
  * egyes elemeket mely más elemek megváltozásakor kell újra kalkulálni, vagy újra ellenőrizni. 

A fentiekkel nem csak az XML állományok ellenőrzése lesz lehetséges, hanem saját bizonylatkitöltő felület létrehozásakor annak működése is támogatható. 

A szabályok deklaratív, xpath formában való publikálása lehetővé teszi, hogy azokat ne legyen szükséges a felhasználói ügyviteli programokba fixen (build time) beépíteni, hanem "konfigurációs elemként" is megadhatók legyenek; így a szabályok esetleges frissítése új programverzió kiadása nélkül is érvényre juttatható. 

# Konkrét szabályrendszer példa
Az alábbiakban letölthető példa fájl bemutatja, hogy milyen formában várható az Xpath szabályrendszer publikálása. Kérjük vegyék figyelembe, hogy ezek korai példák, inkább irányvonalakat mutatnak meg, mint konkrét megoldást. 

A megoldási tervek szerint minden egyes M2M-en keresztül beadható nyomtatványhoz annak egyedi sémája mellett fog tartozni egy-egy XML állomány is, mely az adott nyomtatványra vonatkozó szabályokat tartalmazza. Erre mutatunk példát az alábbi letölthető állományban, mely a B400E nyomtatványon alapul. A példában levő szabályok messze nem teljes körűek, és a struktúra valamint maguk a szabályok is nyers, munkaközi állapotot mutatnak.  

> [!CAUTION]
> Az alább letölthető XML állomány és XSD séma nem tekinthető véglegesnek vagy késznek, ezek jelenleg fejlesztés alatt állnak. Az alábbi példa a jelenlegi aktuális ismereteink alapján készült, de még sok minden változhat a sémák végleges verziójának elkészítéséig! A letölthető állomány csak a jobb megértést és a fejlesztők felkészülését szolgálja, nem specifikáció!

A minta állomány letölthető innen: [B400E_rules_20251022.zip](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/B400E_rules_20251022.zip)

A letölthető zip fájl tartalma: a B400E-hez készült szabályrendszer, valamint az XML állomány szerkezetét meghatározó XSD.