## Netwerkdiagram
Hieronder is een diagram te zien die laat zien hoe de beelden van de GoPro uiteindelijk bij de file server en de gebruiker terecht komt. De GoPro is verbonden met een RTMP server en streamt naar de server. De stream wordt vervolgens opgehaald door een applicatie en wordt door de encoder in de applicatie omgezet naar een bruikbaar stream. De encoded stream wordt opgehaald door een motion detector en door de gebruiker via de website. De motion detector slaat beelden met beweging op in de File system door een API te callen. De gebruiker kan via de website de opgeslagen beelden opvragen door bij de API een call te doen. 

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/553bcb8c-f631-408a-9836-546231777776)


## Containerdiagram
In de onderstaande afbeelding is de containerdiagram te zien vanuit de gebruiker. De web applicatie is verbonden met een Google Login System om de gebruiker te authentiseren en een RTMP server om de stream van de camera van de gebruiker te kunnen bekijken.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/54df908b-f09b-4640-9af7-43cef0c9620e)
 

## Contextdiagram
Het systeem maakt gebruik van de Google Login System. Via de website kan de camera bekeken en beheerd worden.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/2d54521c-d645-4f99-a25f-264124788d4b)

