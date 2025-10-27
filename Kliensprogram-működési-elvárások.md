# Kliensprogram működési elvárások

A kliensprogram regisztrációkor elfogadott feltételek szerint a kliensprogramoknak meg kell felelniük az M2M dokumentációban megadott minimális működési elvárásoknak. Ennek elsősorban az az oka, hogy a kliensprogramok egységes működésén keresztül a teljes megoldás a végfelhasználók számára kiemelten biztonságos és megbízható lehessen. A vonatkozó dokumentáció elérhető a GitHub repositoryban [ezen a helyen](https://github.com/nav-gov-hu/M2M/tree/main/docs/spec).

Ezen az oldalon bemutatjuk ezeket az elvárásokat (dőlttel szedve), és némi magyarázatot is fűzünk hozzájuk. 

Fontos, hogy az ÁSZF értelmében a kliensprogram előírásoknak megfelelő kialakításáért a kliensprogramot regisztráló személy/szervezet felelősséget visel!

> [!WARNING]
>A kliensprogramokra vonatkozó szabályok megsértése biztonsági kockázatokat eredményezhet, amely az M2M végfelhasználók adatainak és digitális identitásának biztonságát is veszélyeztetheti! Ezért kérjük az alábbi szabályokat nagyon komolyan venni a kliensszoftver fejlesztés során! Természetesen ezen szabályokon túl is minden ésszerű biztonsági intézkedést meg kell tenni. 

## Az azonosítási titkok kezelése
* _A kliensprogram az azonosítási titkok közül azokat, melyek tartós tárban való tárolása műszakilag nem feltétlenül szükséges, tartós tárban nem tárolhatja._
* _A kliensprogram azokat az azonosítási titkokat, melyek tartós tárban való tárolása műszakilag szükséges, a tartós tárban mindig olyan módon titkosítva tárolja, hogy az azonosítási titkok reális erőfeszítés árán senki számára ne legyenek megismerhetők._
* _A kliensprogram az azonosítási titkokat semmilyen módon nem teheti a NAV M2M API-n kívül (ember vagy gép számára) megismerhetővé, még műszaki indokokkal (például hibakeresés támogatása okán) sem, melynek értelmében a kliensprogram még a Végfelhasználónak sem teheti megismerhetővé a személyéhez kapcsolódó azonosítási titkokat._
* _A kliensprogram az azonosítási titkokat a NAV M2M API számára kizárólag a NAV M2M API műszaki dokumentációjában részletezett esetekben és módon adhatja át._

Ezek az előírások abból a célból születtek, hogy egyértelművé tegyük az azonosítási titkok kezelésének elvárt módját annak érdekében, hogy a lehetséges mértékig csökkentsük azok illetéktelen kézbe jutásának veszélyét.

Az előírások alapja, hogy a regisztrációs eljárás biztosítja, hogy a Végfelhasználó (személy vagy szervezet) azonosításához szüksége információkat teljes egészében senki sem ismerheti, azok különböző utakon jutottak el a kliens programba, és csak a kliensprogramban, védett módon állnak rendelkezésre. Ez az eljárás nem csak attól véd, hogy a végfelhasználó esetleges óvatlan viselkedése miatt sérüljön a titok, hanem a program megfelelő kialakítása esetén bizonyos fokig védelmet nyújthat az informatikai rendszerhez adminisztrátori hozzáféréssel rendelkező személyek által végzett tevékenységek, illetve man-in-the-middle jellegű támadások ellen is. Ennek a biztonságnak a fenntartása érdekében biztosítani kell, hogy a kliens programban kezelt titkok a programból reális erőfeszítés árán ne legyenek kinyerhetők, illetve egymaga senki se rendelkezhessen ezek megszerzésének képességéve (még a Végfelhasználó se).

## A kliensprogram működése

* _A kliensprogram a rá bízott végfelhasználói azonosító információkat vagy azonosító tokent csak olyan szolgáltatáshoz és adatokhoz való hozzáférés érdekében használhatja, amire a Végfelhasználótól engedéllyel rendelkezik. Ennek biztosítására a kliensprogramnak olyan kialakítással, illetve megoldásokkal kell rendelkeznie, amely biztosítja a kliensprogramot használó Végfelhasználó kliensprogram általi beazonosíthatóságát._
* _A Kliensprogram a NAV M2M API által hozzá eljuttatott adatokat, információkat csak a Végfelhasználó szándékának megfelelő célra használhatja._

Ezeknek az előírásoknak a célja, hogy egyértelművé tegyék, hogy a kliensprogram mindig csak arra használhatja a végfelhasználóhoz tartozó biztonsági adatokat, amire az adott végfelhasználótól engedélyt kapott. Ez különösen fontos természetes személy végfelhasználó esetén, aki végső soron felelősséggel tartozik a kliensprogram által a NAV M2M rendszeren keresztül végzett műveletekért, hiszen az alkalmazott azonosítási metódus a műveleteket a személyéhez fogja kapcsolni. A kliensprogram tehát nem végezhet olyan kommunikációt az M2M API-n, amire a felhasználó nem adott felhatalmazást.

Például nem elfogadható, ha "A" természetes személy nevében úgy indít a kliensprogram műveletet, hogy azt kizárólag "B" személy hagyta jóvá. Ilyen belső vállalati működés esetén vagy "B" személynek is rendelkeznie kell megfelelő regisztrációval, vagy "céges" regisztrációt kell alkalmazni.

Nagyon fontos, hogy ez a kitétel nyilvánvalóan csak akkor teljesülhet, ha a kliensprogram valamilyen módon meg tud arról győződni, hogy mely személy "ül előtte" (az azonosítás módjában azonban a kliensprogram fejlesztőjének szabad keze van).

## A végfelhasználói bizalom biztosítása 

* _A Kliensprogramban a Végfelhasználó számára olyan felhasználói felületet vagy eszközt kell biztosítani, mellyel az átlagos informatikai felkészültségű természetes személy végfelhasználó vagy gazdálkodó szervezet, együttműködő szerv végfelhasználó esetén a regisztrációt végző természetes személy törvényes képviselő a birtokában álló API Key-t a kliensprogramban más személy közreműködése nélkül rögzíteni képes (az API Key titka megőrzésének érdekében)._
* _A kliensprogramban a Végfelhasználó számára olyan felhasználói felületet vagy eszközt kell biztosítani, mellyel az átlagos informatikai felkészültségű természetes személy végfelhasználó vagy gazdálkodó szervezet, együttműködő szerv végfelhasználó esetén a regisztrációt végző természetes személy törvényes képviselő az azonosítási titkokat más személy közreműködése nélkül a kliensprogram adattáraiból visszaállíthatatlanul törölni képes._
* _A kliensprogramban olyan mechanizmust kell kialakítani, mely Végfelhasználó kliensprogramhoz való hozzáférésének megszűnése esetén az adott Végfelhasználóhoz kapcsolódó azonosítási titkokat a kliensprogram adattáraiból automatikusan és visszaállíthatatlanul törli._
* _A kliensprogramban a Végfelhasználó számára olyan felhasználói felületet vagy eszközt kell biztosítani, mellyel az átlagos informatikai felkészültségű természetes személy végfelhasználó a személyéhez vagy gazdálkodó szervezet, együttműködő szerv végfelhasználó esetén az arra jogosult a Végfelhasználó személyéhez kapcsolódó azonosítási titkok felhasználásával elvégzett NAV M2M API hívások főbb üzleti jellemzőit bemutató naplóhoz legalább 90 napra visszamenőleg hozzáférhet._

Ezek az intézkedések a felhasználó NAV M2M rendszerbe vetett bizalma biztosítása, megerősítése érdekében született; a felhasználónak ezek teljesülése esetén kevésbé kell tartania attól, hogy a személyes azonosító adataival bárki visszaélhet, illetve ellenőrzést kap a nevében (de adott esetben távollétében) végrehajtott műveletek fölött. 

Az első előírás azt biztosítja, hogy a végfelhasználó az API Key-t anélkül rögzíthesse a kliensprogramban, hogy azt át kellene adnia harmadik személynek. Ez nyilvánvaló feltétele a titok megfelelően bizalmas kezelésének. 

A második előírás célja, hogy a végfelhasználó a személyéhez kötődő azonosítási információkat bármikor harmadik személy közreműködése nélkül törölhesse a rendszerből, ha bármilyen okból annak veszélyét érzékeli, hogy azonosító adataival visszaélés történhet (hiszen az azonosító adatokkal végzett M2M API műveletek végsősoron az ő személyéhez lesznek kapcsolva).  

A harmadik előírás a második kiterjesztéseként a törlést automatikusan biztosítja, ha a felhasználónak erre (hozzáférés hiányában) már nem lenne lehetősége.  

A naplózásra vonatkozó előírás célja, hogy a felhasználó szükség esetén meggyőződhessen arról, hogy valóban csak az általa jóváhagyott műveletek történtek.     

Természetesen a "felhasználói felület vagy eszköz" mibenlétére és működésére vonatkozóan nem teszünk előírást. Ez épp úgy lehet egy grafikus felhasználói felületen létrehozott űrlap, mint egy parancssori eszköz, vagy egyéb; a lényeg, hogy az átlagos felkészültségű  felhasználó képes legyen ennek használatára! 

## Egyéb előírások
* _A kliensprogramban olyan mechanizmust kell kialakítani, amely a kliensprogram új regisztrációval nem járó verzióváltása, újratelepítése vagy más hasonló esemény esetén lehetővé teszi az elvégzett felhasználói regisztrációkból származó azonosítási titkok áthelyezését az új programpéldányba._
* _A NAV M2M API dokumentációjában bemutatott, az API Key rögzítése után induló automata aktiválási folyamat a kliensprogram által teljesen automatizáltan, emberi közreműködés nélkül kell, hogy megvalósuljon._
* _A kliensprogramban a Végfelhasználó számára olyan felhasználói felületet vagy eszközt kell biztosítani, mellyel az átlagos informatikai felkészültségű természetes személy végfelhasználó a személyéhez vagy gazdálkodó szervezet, együttműködő szerv végfelhasználó esetén az arra jogosult a Végfelhasználó személyéhez kapcsolódó NAV M2M API felhasználó nevet (de nem a titok részét képző információkat!), valamint a kliensszoftver client ID-ját (de nem a client secretet!), megnevezését és pontos verziószámát megismerheti (például technikai bejelentés tétele céljából)._

Ezek az előírások a teljes NAV M2M rendszer általános jó működése érdekében születtek.