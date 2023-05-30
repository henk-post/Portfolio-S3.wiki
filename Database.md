Motohut slaat op de volgende 2 plekken data op.

## Firebase Storage
Alle beelden worden opgeslagen in Firebase Storage. Daarin is een zogenoemde bucket gemaakt die te benaderen is met de volgende url: [gs://motohut-security.appspot.com](https://console.firebase.google.com/project/motohut-security/storage/motohut-security.appspot.com/files)
In de bucket staan folders. Elke gebruiker heeft een eigen folder, die te vernoemd is naar het e-mailadres van de gebruiker. Dit is gedaan omdat een email adres uniek is per gebruiker. In de folder staan de beelden van de betreffende gebruiker.

## Datastore
Naast de beelden worden van een gebruiker ook adresgegevens opgeslagen. Dit wordt gedaan in Google Datastore. Naar mijn ervaring werkt het ongeveer het zelfde als een MySQL of MsSQL database, maar dan makkelijker benaderbaar omdat alles binnen een Firebase project zit. Zo kan via een plek (Google I&AM) geregeld worden wie de database mag benaderen. 
![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/4f75e8c6-4cdf-4119-97df-2ae88f74d679)
