Felhasználói regisztrációt bármely természetes személy és 2025. február 1-től már szervezet is végrehajthat, a NAV Ügyfélportálra bejelentkezett  szervezet képviselőjeként, amennyiben az általa képviselt szervezet profiljából indítja a Felhasználói regisztrációt.

A felhasználói regisztráció az ÜPO kezdő oldalán a További Ügyintézési lehetőségek felületen az M2M regisztráció csempére kattintva kezdeményezhető.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_1.png)

legörgetve válasszuk az M2M regisztráció csempét:

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_2.png)

A megjelenő opciók közül a _Felhasználó regisztráció_ csempén a _Regisztráció kezelése_ gombot kell megnyomni.
![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_3.png)

Alaphelyzetben a Korábbi regisztráció tabfül adatai jelennek meg.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_4.png)

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_5.png)

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_6.png)

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_7.png)

Új regisztráció kezdeményezése érdekében az _Új regisztráció_ tabfület kell választani.

A megjelenő felületen először a kliensprogram tulajdonosa által a felhasználó részére átadott _kliensprogram azonosítót_ **(nem a jelszót!)** kell bemásolni a megfelelő mezőbe. Ezen művelet hatására a kliensprogram felhasználásáért felelős adózó adatai automatikusan kitöltésre kerülnek.

**Kizárólag hivatali kapuval rendelkező szervezet regisztrációjához kapcsolódó információ**: amennyiben a felhasználói regisztrációt hivatali tárhellyel rendelkező szervezet képviselője hajtja végre a szervezet ÜPO profiljából, a Hivatalként regisztrál mezőt be kell pipálni. A megjelenő kitöltendő mezőbe be kell írni a regisztráló szervezet KRID azonosítóját, amelyhez tartozó hivatali tárhelyre fogja megküldeni az M2M csatornán beküldött elektronikus űrlapok tekintetében az elfogadó nyugtákat a NAV. A beírt KRID azonosítóhoz tartozó hivatal adatai automatikusan kitöltésre kerülnek. Fontos, hogy az űrlapbeküldési tranzakció során a regisztrációkor megadott KRID azonosítótól eltérő KRID azonosító is megadható, ebben az esetben erre a hivatali tárhelyre küldi a NAV az elfogadó nyugtákat és nem a regisztrációkor megadott KRID azonosítóhoz tartozó hivatali tárhelyre.

A regisztráció elnevezése szabadon választható.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_8.png)

Az _Általános szerződési feltételeket_, az _Adatvédelmi tájékoztatót_ és a _nyilatkozatot_ át kell tekinteni és el kell fogadni, majd a regisztráció elküldése gombra kell kattintani.

A Felhasználói regisztrációt kezdeményező természetes személy vagy szervezet tárhelyére a NAV értesítést küld a felhasználói regisztrációról, mely tartalmazza a 72 óráig aktiválható API-keyt.

![alt](https://github.com/nav-gov-hu/M2M/blob/main/docs/wikicontent/felhaszn%C3%A1loi_reg_9.png)

Az API-keyt meg kell adni a felhasználói regisztráció során hivatkozott kliensprogram által nyújtott felhasználói felületen vagy funkcióban. A kliensprogram ezután automatikusan elvégzi az aktiválási folyamatot és ezzel a csatorna a felhasználó számára azonosított, és használható lesz. A regisztráció aktiválására a regisztrációt követően 72 óra áll rendelkezésre.  

> [!CAUTION]
> A NAV soha nem kéri el Öntől az API key-t, sem ügyintézéskor sem egyéb esetben! Az API key-t ne árulja el senkinek!

**Amennyiben a regisztrációt követően 72 órán belül nem történik meg a regisztráció aktiválása, a regisztráció lejárt aktiválási határidő státuszt kap és a regisztrációs folyamatot meg kell ismételni!**