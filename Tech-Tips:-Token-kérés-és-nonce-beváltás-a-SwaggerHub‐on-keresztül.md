Ezen az oldalon azt írjuk le, hogy hogyan lehet letesztelni, kipróbálni a SwaggerHub-on manuálisan a nonce beváltási (és az ehhez szükséges token igénylési) folyamatot.

> [!CAUTION] 
> Az itt leírt folyamat természetesen csak a fejlesztői környezetben alkalmazható, az éles környezetben a nonce beváltás csak a [Kliensprogram működési elvárások](https://github.com/nav-gov-hu/M2M/wiki/Kliensprogram-m%C5%B1k%C3%B6d%C3%A9si-elv%C3%A1r%C3%A1sok) oldalon ismeretett elvárások szerint működő kliens programmal, zárt rendszeren keresztül valósítható meg!

A tesztelés előfeltétele, hogy rendelkezzünk az ÜPO-n a **fejlesztői környezetre** elvégzett kliens- és felhasználói regisztrációval.

Az alábbi tesztsorozat a következő lépéseket tartalmazza:
* Hozzáférési token igénylése (amely kizárólag a Nonce beváltási funkcióra ad jogot)
* Nonce beváltás funkció meghívása.

***

1. 
A SwaggerHub-on nyissuk meg a NavM2MCommon API oldalát: 

[https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common/1.1](https://app.swaggerhub.com/apis/NAVGOVHU/m2m_common/1.1)

2.
A teszteléshez értelemszerűen a NAV fejlesztői rendszerét kell használni, ezért a **Servers** lenyíló menüben megjelenő opciók közül válasszuk ki a "Fejlesztői célú szolgáltatási végpontot": 
<img alt="1" src="https://github.com/user-attachments/assets/760acd3a-fe33-483e-82c7-bbf1b5a7befd" />

3.
Keressük meg a TokenService alatt a createToken műveletet, nyissuk ki és használjuk a "Try it out" gombot: 
<img alt="Képernyőkép 2025-12-16 104255" src="https://github.com/user-attachments/assets/fd71bc03-3965-43c4-8cbd-c5c9309abca0" />

4.
Töltsük ki a header paramétereket. 
Adjuk meg a request-ben az ÜPO regisztrációkor kapott adatokat. 
Használjuk az execute gombot: 
<img alt="Képernyőkép 2025-12-16 104703" src="https://github.com/user-attachments/assets/9b5bc8de-28f9-446d-851d-7d895171bc8e" />

5.
A válasz státusz kódja 200 kell legyen és a válaszban megjelenik az accessToken. 
Ennek tartalmát másoljuk a vágólapra. 
<img alt="Képernyőkép 2025-12-16 104809" src="https://github.com/user-attachments/assets/1b165864-56a5-4df1-b497-a76a848b2ace" />

6.
Térjünk vissza a képernyő tetejére, nyomjuk meg az Authorize gombot.

A felugró ablakban másoljuk be az access tokent, és használjuk az Authorize gombot: 
<img alt="Képernyőkép 2025-12-16 104909" src="https://github.com/user-attachments/assets/4d66c1f2-d7d5-43c0-9f65-6cef3a74749a" />

7.
Ezután hívjuk meg a UserregistrationService alatt a redeemNonce végpontot (Try it out). 

Az üzenet törzsben nonce értékként a korábban megkapott "aláírókulcs második felének kiváltáshoz szükséges egyszer használatos kód" értéket kell megadni.
Az Execute gomb megnyomása után az alábbi választ kell, hogy kapjuk: 
<img alt="Képernyőkép 2025-12-16 105100" src="https://github.com/user-attachments/assets/7fab8b99-4bed-4253-8e43-9a543508dbaa" />

Látható, hogy a kapott válasz tartalmazza azt a biztonsági elemet ("signatureKeySecondPart"), amit a regisztrációkor az API Key részeként kapott első résszel összefűzve megkapjuk a tényleges aláíró kulcsot.

Normál esetben (a fenti folyamat szoftverből történő automatikus végrehajtása esetében) ezzel biztosítható, hogy az aláíró kulcs csak magában a szoftverben áll össze, és azt senki nem ismerheti. 
