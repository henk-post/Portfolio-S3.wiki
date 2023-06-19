## Continuous Integration  / Continuous Delivery
Met behulp van Github Actions heb ik Continuous Integration / Continuous Delivery kunnen toepassen op de API van het individuele project. Hieronder staat het worfklow bestand: main.yml.
```
name: Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v2.4.1

    - name: Setup .NET
      uses: actions/setup-dotnet@v1.9.0
      with:
        dotnet-version: 7.0.x

    - name: Restore dependencies
      run: dotnet restore

    - name: Build
      run: dotnet build --no-restore
```
In het workflow bestand staan de opdrachten volgens een stappenplan die worden uitgevoerd. In dit geval wordt een build gedaan van een.NET 7.0 applicatie. Dit gebeurt elke keer als er iets naar de main branche wordt gepushed. Vervolgens komt er te staan of de build geslaagd is (met eventuele warnings), of dat de build niet gelukt is met de daarbij horende error. 

Hieronder een overzicht van de builds die zijn uitgevoerd.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/872091ef-94bc-4ada-a4d3-2f428607a7e3)

## Continuous Integration / Continuous Deployment
Het zou ook mogelijk zijn om, bij een geslaagde build, de nieuwe versie van de applicatie te deployen en publishen. Dit wordt Continuous Integration / Continuous Deployment genoemd. 

Continuous Delivery (CD) is een uitbreiding van Continuous Integration (CI) waarbij alle code wijzigingen automatisch worden gedeployed naar een test- en/of productieomgeving na de build fase. Dit betekent dat je naast geautomatiseerd testen ook een geautomatiseerd release proces hebt en je je applicatie op elk moment kunt deployen door op een knop te drukken 

Continuous Deployment gaat nog een stap verder dan Continuous Delivery. Bij Continuous Deployment worden alle code wijzigingen automatisch gedeployed naar productie zonder dat er handmatige acties nodig zijn. Dit betekent dat elke code wijziging die door de build en test fase komt automatisch wordt gedeployed naar productie

Het belangrijkste verschil tussen Continuous Delivery en Continuous Deployment is dus dat bij Continuous Delivery deployments handmatig worden getriggerd, terwijl bij Continuous Deployment deployments volledig geautomatiseerd zijn.

## Code scan
Door de volgende stukje code toe te voegen aan het workflow bestand, wordt bij elke push naar de main branche ook een code scan uitgevoerd.
```
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: csharp
        
    - name: Autobuild
      uses: github/codeql-action/autobuild@v2

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2

```
CodeQL is een code-analyse-engine ontwikkeld door GitHub om beveiligingscontroles te automatiseren. CodeQL analyseert de code door deze om te zetten in een doorzoekbaar formaat en vervolgens te zoeken naar kwetsbare patronen erin, zoals het verzenden van ongezuiverde gebruikersgegevens naar een database-aanroep. In dit geval wordt CodeQL gebruikt om te zoeken naar beveiligingskwetsbaarheden en coderingsfouten. Als CodeQL een potentieel probleem in de code vindt, zal GitHub een waarschuwing weergeven in de repository. Nadat de code die de waarschuwing heeft geactiveerd is gerepareerd, sluit GitHub de waarschuwing.

## CI/CD Front End
Bij de front end heb ik CI/CD toegepast op de volgende manier:
1. Er wordt een push gedaan naar de main branche
2. De Vercel app implementeert automatisch de nieuwste versie van de main branche 
3. Op de Vercel website is de nieuwste versie live

Link naar de site: [https://motohutsecurityfe.vercel.app/](https://motohutsecurityfe.vercel.app/)

Het enige wat ik hiervoor moest doen is de repository koppelen aan het Vercel project.

## CI/CD Back End
Om deployment bij de Back End te implementeren heb ik bij Google Cloud een Cloud Run service aangemaakt. Deze heb ik gekoppeld aan de repository van de API. Telkens wanneer er een push naar de main branche plaatsvindt, genereert de Cloud Engine automatisch een artifact. Een artifact is een gecompileerd pakket van de broncode en afhankelijkheden van je API. Vanuit het artifact wordt een container gemaakt. Een container is een lichtgewicht en geïsoleerde omgeving waarin de applicatie wordt uitgevoerd, inclusief alle benodigde afhankelijkheden. Het containerimage wordt vervolgens gedeployed naar de Cloud Run Service, waardoor de API nu op de laatste versie draait.

Ook worden de integratietesten voor de API uitgevoerd, elke keer als een push wordt gedaan naar de main branche. 
Dat is geregeld met onderstaand stukje van het workflow bestand:
```
    - name: Test
      run: dotnet test Motohut_Integratrietesten/ --no-build --verbosity normal
```

In onderstaand afbeelding zijn de instelling voor de continuous deployment in Cloud Run te zien. 
![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/a6ff5451-fa33-4aec-84fb-291b8060043a)

Link naar de API: [https://motohut-securityapidelaatste-7fukt22tya-nw.a.run.app](https://motohut-securityapidelaatste-7fukt22tya-nw.a.run.app)