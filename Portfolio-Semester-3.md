# Portfolio Burak S3

## Motohut Security
Voor het individuele project heb ik een fullstack applicatie gemaakt waarbij camerabeelden kunnen worden opgeslagen en afgespeeld. De bedoeling is dat iemand die bijvoorbeeld thuis een camera heeft hangen deze kan verbinden met de applicatie. Hiervoor is het wel noodzakelijk dat de camera toegang heeft tot het internet.

## Front End
De Front End heb ik met behulp van de React framework gemaakt. De gebruiker logt in met zijn Google Account. De authenticatie gaat via Google Login. De gebruiker dient ook geregistreerd te zijn bij Motohut zelf.

### Authenticatie
Als de gebruiker op registreren drukt krijgt hij een form te zien waarin hij zijn adresgegevens kan invullen. Zodra hij geregistreerd is kan hij inloggen en komt hij op de homepagina terecht.

![image](https://github.com/henk-post/Portfolio-S3/assets/79155093/9958ed8b-bc4e-4173-9b33-7558faabf3d7)

In de App.js heb ik de volgende stukje code staan:
```javascript  
useEffect(() => {
    const unsubscribe = auth.onAuthStateChanged((user) => {
      if (user) {
        setUser(user);
      } else {
        navigate('/');
      }
    });
    return unsubscribe;
  }, [navigate]);
```

Hierdoor wordt gecheckt of de gebruiker is ingelogd. Als dit niet het geval is wordt hij doorgestuurd naar de inlogpagina. Hiermee wordt voorkomen dat de gebruiker op een pagina terechtkomt waar hij niet hoort te komen.
Ik maak daarbij gebruik van de useEffect hook zodat de check altijd wordt uitgevoerd.

### API Calls
Om data op te kunnen halen van de database worden calls naar de API gestuurd. Alle API calls staan in een bestand, genaamd APICalls.js. Andere componenten kunnen de nodige functions importeren uit de APICalls.js. Hierdoor blijven de functies en variabelen van de API overzichtelijk en daardoor makkelijker onderhoudbaar. 
```javascript
//Importeren van de nodige functies
import { checkIfEmailExists, createUserData } from "./APICalls";
```
```javascript APICalls.js
export const checkIfEmailExists = async (email) => {
    try {
        const response = await fetch(
            `${Url}/CheckEmail?email=${encodeURIComponent(email)}`
        );
        const data = await response.json();
        const id = data.id;
        if (id === "0") {
            // Email niet gevonden
            return false;
        } else {
            // Email gevonden
            return true;
        }
    } catch (error) {
        // Foutbericht
        console.log("Account checken mislukt." + error);
        return false;
    }
};
```

De checkIfEmailExists functie controleert of de opgegeven emailadres voorkomt in de database. Hiermee wordt gecontroleerd of de gebruiker al geregistreerd is of niet.
## API


## Database


## Leerdoelen
Om de leerdoelen te kunnen aantonen heb ik gebruik gemaakt van verschillende technologieën en methodes. 

1. You design and build user-friendly, full-stack web applications.

2. You use software tooling and methodology that continuously monitors and improve the software quality during software development.

3. You can implement the software process for your project according to a given agile software development method.

4. You implement a (semi)automated software release process that matches the needs of the project context

5. You recognize and take into account cultural differences when working with multi-site teams and are aware of ethical aspects in software development.

6. You translate (non-functional) requirements to extend existing (architectural) designs and can validate them using multiple types of test techniques.

7. You can explain simple business processes and relate them to the development of your software project.

8. You act in a professional manner during software development and learning.


