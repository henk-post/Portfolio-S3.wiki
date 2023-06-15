
## Gebruikstesten Front End
Om de bruikbaarheid en ervaring van gebruikers bij de front end te testen, heb ik een persoon een aantal opdrachten gegeven om uit te voeren op de website. Het betreft een persoon die eigenaar is van meerdere webshops, en daardoor ook de nodige kennis heeft op het gebied van UI en UX. Uit de tests zijn een aantal aanbevelingen/verbeterpunten naar voren gekomen. Dit is voor mij handig omdat ik dan ook input krijg van iemand die als gebruiker de front-end gebruikt, en ik de functionaliteiten daarop kan afstemmen. Dat zorgt uiteindelijk voor een betere UX.

### User test 1
**Opdracht:** Log in en speel video genaamd GH019613_compressed.mp4 af.\
**Gelukt:** Ja\
**Opmerkingen:**\
-Bestandgrootte in principe niet interessant.\
-Datum wel, deze staat er niet bij.\
-Naam kunnen wijzigen, opmerking/label kunnen toevoegen zou handig zijn.\
-Thumbnail als fotootje bij het overzicht\
-Sorteerfunctie op bijv. datum of alfabet of afspeelduur zou handig zijn

### User test 2
**Opdracht:** Maak een account aan.\
**Gelukt:** Nee\
**Opmerkingen:**\
Door een bug opende de form niet, en werd geen account aangemaakt in de database. Hierdoor kan de gebruiker niet inloggen. Knop om te registeren was wel gevonden.

## React Test
Het doel van testen in React is om ervoor te zorgen dat de code werkt zoals bedoeld en om fouten te voorkomen bij het aanbrengen van wijzigingen in de code. Door tests te schrijven voor de componenten kan ik verifiëren dat ze correct werken onder verschillende scenario’s en met verschillende invoer. 

### App.js component test
Wanneer een gebruiker niet ingelogd is hoort hij doorverwezen te worden naar de inlogpagina, wanneer hij een ander pagina probeert te openen. Om dit te testen in de App.js is de volgende test geschreven.
```javascript
import React from 'react';
import { render, waitFor } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import { auth } from './firebase';

jest.mock('./firebase', () => ({
  auth: {
    onAuthStateChanged: jest.fn(),
  },
}));

describe('App', () => {
  it('verwijzen naar inlogpagina als gebruiker niet ingelogd is', async () => {
    window.history.pushState({}, '', '/home');

    auth.onAuthStateChanged.mockImplementation((callback) => {
      callback(null);
      return jest.fn();
    });

    render(
      <BrowserRouter>
        <App />
      </BrowserRouter>
    );

    await waitFor(() => expect(window.location.pathname).toBe('/'));
  });
});

```
Deze test simuleert een situatie waarbij iemand die niet ingelogd is de Home pagina probeert te openen. Vervolgens bekijkt de test of de gebruiker verwezen wordt naar de inlogpagina.

### VideoStream component test
In het individuele project heb ik een component genaamd VideoStream.js. De component zorgt ervoor dat de gegevens van een video weergeven worden en dat de video afgespeeld en gedownload kan worden. Om zeker te weten dat de elementen juist weergegeven worden heb ik de volgende test geschreven:
```javascript
import React from 'react';
import { render, screen } from '@testing-library/react';
import { MemoryRouter } from 'react-router-dom';
import VideoStream from './VideoStream';
import filesize from 'filesize';

describe('VideoStream', () => {
  const video = {
    name: 'Test Video',
    size: 1024,
    downloadUrl: 'https://example.com/test.mp4',
  };

  beforeEach(() => {
    render(
      <MemoryRouter initialEntries={[{ pathname: '/video/1', state: { video } }]}>
        <VideoStream />
      </MemoryRouter>
    );
  });

  it('juiste naam en bestandgrootte', () => {
    expect(screen.getByText(video.name)).toBeInTheDocument();
    expect(screen.getByText(`Size: ${filesize(video.size)}`)).toBeInTheDocument();
  });

  it('videospeler gebruikt juiste afspeel-Url', () => {
    expect(screen.getByTestId('video-player-source').src).toBe(video.downloadUrl);
  });

  it('downloadbutton met juiste downloadbutton, en bestandnaam', () => {
    const downloadButton = screen.getByText('Download').closest('a');
    expect(downloadButton.href).toBe(video.downloadUrl);
    expect(downloadButton.download).toBe(video.name);
  });
});
```

De bovenstaande test bestaat uit 3 onderdelen:
1. Op de pagina worden de juiste bestandnaam en bestandgrootte weergeven
2. Videospeler gebruikt de juiste url
3. Downloadbutton op de pagina is er en gebruikt de juiste url en bestandnaam

## Back End Testen

### Integratietesten
Voor de API heb ik integratietesten gemaakt. Dit zijn testen om te kijken of verschillende componenten als een geheel goed werken. Hieronder staan twee test methods. De test framework die ik heb gebruikt is nUnit.

```c#
[Test]
        public async Task GetVideoFilesAsync_ValidInput_ReturnsListOfVideoFileInfo()
        {
            // Arrange
            string email = "test@example.com";

            // Act
            List<VideoFileInfo> result = await _mockFirebaseStorageService.GetVideoFilesAsync(email);

            // Assert
            Assert.IsInstanceOf<List<VideoFileInfo>>(result);
            Assert.AreEqual(2, result.Count);
            Assert.AreEqual("video1.mp4", result[0].Name);
            Assert.AreEqual(12345, result[0].Size);
            Assert.AreEqual("https://downloadlink.com/video1.mp4", result[0].DownloadUrl);
            Assert.AreEqual("video2.mp4", result[1].Name);
            Assert.AreEqual(67890, result[1].Size);
            Assert.AreEqual("https://downloadlink.com/video2.mp4", result[1].DownloadUrl);
        }

        [Test]
        public async Task GetVideoFilesAsync_ValidInput_ReturnsEmptyList()
        {
            // Arrange
            string email = "test123@example.com";

            // Act
            List<VideoFileInfo> result = await _mockFirebaseStorageService.GetVideoFilesAsync(email);

            // Assert
            Assert.IsInstanceOf<List<VideoFileInfo>>(result);
            Assert.AreEqual(0, result.Count);
        }
```

Er wordt getest of de method GetVideoFilesAsync onder verschillende omstandigheden de juiste resultaten geeft. Hiervoor is ook een dummy versie van de FirebaseStorageService gemaakt ter vervanging van de live database. 













































































































































































































































































































































































































































































































































































































































































































































































































