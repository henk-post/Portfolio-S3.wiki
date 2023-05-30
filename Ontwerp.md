## Netwerkdiagram
Hieronder is een diagram te zien die laat zien hoe de beelden van de GoPro uiteindelijk bij de file server en de gebruiker terecht komt. De GoPro is verbonden met een RTMP server en streamt naar de server. De stream wordt vervolgens opgehaald door een applicatie en wordt door de encoder in de applicatie omgezet naar een bruikbaar stream. De encoded stream wordt opgehaald door een motion detector en door de gebruiker via de website. De motion detector slaat beelden met beweging op in de File system door een API te callen. De gebruiker kan via de website de opgeslagen beelden opvragen door bij de API een call te doen. 

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/553bcb8c-f631-408a-9836-546231777776)


## Containerdiagram
In de onderstaande afbeelding is de containerdiagram te zien vanuit de gebruiker. De web applicatie is verbonden met een Google Login System om de gebruiker te authentiseren en een RTMP server om de stream van de camera van de gebruiker te kunnen bekijken.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/54df908b-f09b-4640-9af7-43cef0c9620e)
 

## Contextdiagram
Het systeem maakt gebruik van de Google Login System. Via de website kan de camera bekeken en beheerd worden.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/2d54521c-d645-4f99-a25f-264124788d4b)

## User stories
Om te achterhalen welke functionaliteiten de applicatie nodig heeft heb ik een aantal user stories geformuleerd.

1.	Als gebruiker wil ik een op een dashboard een overzicht zien zodat ik relevante gegevens kan inzien
2.	Als gebruiker wil ik een melding krijgen zodra de sensor/camera een beweging ziet zodat ik geattendeerd word op een mogelijke diefstal
3.	Als gebruiker wil ik de camera die in de garage staat altijd kunnen bekijken via de website zodat ik kan zien of alles nog is zoals het hoort
4.	Als gebruiker wil ik gebeurtenissen die in de afgelopen 3 weken zijn gebeurd ten alle tijden kunnen inzien in een overzicht zodat ik een incident later nog kan inzien
5.	Als gebruiker wil ik de camera voor een bepaalde tijd kunnen uitzetten zodat ik van te voren kan plannen wanneer het weer aangaat
6.	Als gebruiker wil ik de camera aan en uit kunnen zetten zodat het niet aanstaat wanneer dat niet nodig is


