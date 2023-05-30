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

## CORS

## API Calls
In de API staat de volgende method:

```c#
public async Task<List<VideoFileInfo>> GetVideoFilesAsync(string email)
        {
            var videoFiles = new List<VideoFileInfo>();

            try
            {
                // Use a `await foreach` loop to iterate over the objects in the bucket
                var folderPath = $"{email}";
                await foreach (var storageObject in _storageClient.ListObjectsAsync(_bucketName, folderPath))
                {
                    if (storageObject.Name.EndsWith(".MP4") || storageObject.Name.EndsWith(".mp4"))
                    {
                        var fileSize = storageObject.Size != null ? (long)storageObject.Size : 0;
                        var fileName = storageObject.Name.Substring(folderPath.Length);

                        var videoFileInfo = new VideoFileInfo
                        {
                            Name = fileName,
                            Size = fileSize,
                            DownloadUrl = await GetDownloadUrlAsync(email, fileName)
                        };
                        videoFiles.Add(videoFileInfo);
                    }
                }
            }
            catch (Google.GoogleApiException ex)
            {
                throw ex;
            }

            return videoFiles;
        }
```

De method GetVideoFilesAsync gebruikt één parameter, het email van de gebruiker. De method returnt een array met de naam, grootte en een downloadUrl van elke video die in de folder van de gebruiker bevindt. De bestanden moeten eindigen met .mp4, zodat alleen videos worden geladen. 

Hieronder staat de GetDownloadUrlAsync method die een link genereert. Met de link kan de video afgespeeld en gedownload worden door de gebruiker. Na één uur is de link niet meer bruikbaar.

```c#
public async Task<string> GetDownloadUrlAsync(string folderName, string objectName)
        {
            var fullObjectName = $"{folderName}{objectName}";
            var url = await _urlSigner.SignAsync(_bucketName, fullObjectName, TimeSpan.FromHours(1));
            return url;
        }
```