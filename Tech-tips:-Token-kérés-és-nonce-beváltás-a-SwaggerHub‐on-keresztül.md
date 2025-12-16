A server opciók közül válasszuk ki a fejlesztői végpontot:
<img width="1897" height="920" alt="1" src="https://github.com/user-attachments/assets/760acd3a-fe33-483e-82c7-bbf1b5a7befd" />

Keressük meg a createToken szolgáltatást és használjuk a Try it out gombot:
<img width="1897" height="923" alt="Képernyőkép 2025-12-16 104255" src="https://github.com/user-attachments/assets/fd71bc03-3965-43c4-8cbd-c5c9309abca0" />

Töltsük ki a header paramétereket.
Adjuk meg a request-ben az ÜPO regisztrációkor kapott adatokat.
Használjuk az execute gombot:
<img width="1898" height="921" alt="Képernyőkép 2025-12-16 104703" src="https://github.com/user-attachments/assets/9b5bc8de-28f9-446d-851d-7d895171bc8e" />

A válasz státusz kódja 200 kell legyen és a válaszban megjelenik az accessToken.
Ennek tartalmát másoljuk a vágólapra.
<img width="1899" height="927" alt="Képernyőkép 2025-12-16 104809" src="https://github.com/user-attachments/assets/1b165864-56a5-4df1-b497-a76a848b2ace" />

Térjünk vissza a képernyő tetejére, használjuk az Authorize gombot és másoljuk be az accessToken-t:
<img width="1894" height="928" alt="Képernyőkép 2025-12-16 104909" src="https://github.com/user-attachments/assets/4d66c1f2-d7d5-43c0-9f65-6cef3a74749a" />

Ezután meghívva a redeemNonce végpontot a korábban megkapott "aláírókulcs második felének kiváltáshoz szükséges egyszer használatos kód" értékkel, az alábbi választ kell, hogy kapjuk:
<img width="1897" height="921" alt="Képernyőkép 2025-12-16 105100" src="https://github.com/user-attachments/assets/7fab8b99-4bed-4253-8e43-9a543508dbaa" />

