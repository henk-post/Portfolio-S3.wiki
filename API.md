Om data te kunnen ophalen en versturen van en naar de database heb ik een API gemaakt. De API is gemaakt met ASP.Net Core 7. 

## Firebase 
De API is verbonden met Firebase Storage en Firebase Datastore. Om te kunnen verbinden met Firebase is een Google Service account nodig. In de Google Service account zijn de toegangsrechten vastgesteld. Daarvan wordt een credentials bestand gemaakt, genaamd JSON Key. Door middel van de key kan Firebase de API toegang geven tot het project, en kan de API calls uitvoeren naar Firebase. 

In Firebase Storage kunnen regels worden gemaakt voor wie met de Storage kan verbinden, en wat die mag doen. De Firebase Storage hanteert de onderstaande regels, waardoor alleen de Service Account die de API gebruikt toegang krijgt tot de Firebase Storage.
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.token.email == 'motohutapi2@motohut-security.iam.gserviceaccount.com';
    }
  }
}
```

### Firebase Storage
In Firebase Storage worden de beelden van gebruikers opgeslagen. Voor elke gebruiker wordt een folder aangemaakt waarin zijn/haar beelden opgeslagen worden. De naam van de folder is gelijk aan de email-adres van de gebruiker, omdat die uniek is en gekoppeld kan worden met de gebruiker. 