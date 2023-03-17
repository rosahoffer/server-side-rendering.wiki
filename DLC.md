### Analyseren

***

In de analysefase heb ik geïnventariseerd wat er moest gebeuren om deze taak uit te voeren. Voordat ik ben begonnen met het ontwikkelen van deze leertaak hebben we samen in een groepje met de opdrachtgever een meeting gehouden om grip te krijgen op de opdracht. Hier hebbben we samen besproken wat de opdrachtgever goed en bruikbaar vond. Dit hebben we verwerkt in een miro board.

![image](https://user-images.githubusercontent.com/112861375/225880172-0473e339-3a91-41af-b5be-ac855e8fd8b6.png)


Hierna heb ik een debriefing geschreven aan de opdrachtgever en heb ik een todo lijst gemaakt, zodat ik een overzicht kreeg voor aankomende taken die uitgevoerd moeten worden.

* [Check hier mijn debriefing](https://oval-ice-1bd.notion.site/Debriefing-Buurtcampus-Oost-fd863270309749808d8df7ad1950ad2b)

Vervolgens heb ik de leertaak geforkt en gecloned naar mijn systeem en heb ik Node en de bijbehorende packages geïnstalleerd voor het installeren van mijn ontwikkelomgeving. 

### Ontwerpen

***

Ik ben begonnen met het schetsen van een desktop en mobile versie om een idee voor mezelf te realiseren. Zie hieronder de schetsen.

* **Desktop-versie**


![plantswap-desktop-schets](https://user-images.githubusercontent.com/112861375/223757523-2eea9727-1bdd-404d-a83e-c3eb37b48eb7.png)


* **Mobile-versie**

![plantswap-mobile-schets](https://user-images.githubusercontent.com/112861375/223757537-4ac19d0c-c897-4d58-a115-228f6ee2066f.png)


Vervolgens heb ik in Figma mijn schetsen uitgewerkt, om een digitaal overzicht te krijgen welke stappen ik moet maken voor de bouwfase. Zie hier de link naar mijn Figma schets: 

https://www.figma.com/file/VIHvJEtTZJyOjXpAzeksh7/Buurtcampus-Oost%2FPlantSwap?node-id=0%3A1&t=wbDxAUzLqt5vkrqI-1

### Bouwen

***

Voor het laten tonen van de stekjes in mijn website heb ik een forEach gebruikt. Dit ziet er als volgt uit:

```html

<% stekjes.forEach(stekje => { %>
  <div>
    <div class="image-plant-wrapper">
      <img class="image-plant" src="<%= stekje.fotos[0].original%>" width="<%= 
      stekje.fotos[0].width%>" height="<%= stekje.fotos[0].height%>" loading="lazy">
    </div>
    <h4> <%= stekje.naam %> </h4>
    <p> <%= stekje.aanmelddatum %> </p>
  </div>
<% }) %>

```

Verder wou ik graag op de homepage 3 stekjes laten zien en op de detailpage alle stekjes. Ik had geen idee hoe dit moest en hiervoor heb ik hulp gevraagd bij Krijn. Krijn vertelde dat we de link van de API gingen aanpassen met first of 3. Hierdoor kon ik 3 stekjes laten zien inplaats van allemaal. Krijn heeft me geholpen hoe ik dit moest verwerken in mijn index.js. Dit zag er als volgt uit:

```js
// Maak een route voor de index
app.get('/', async function (req, res) {
  const url = ('https://api.buurtcampus-oost.fdnd.nl/api/v1/stekjes?first=3')
  const data = await fetch (url).then ((response)=> response.json())  
  res.render('index', data)
})

// Route voor index 2
app.get('/index2', async function (req, res) {
  const url = ('https://api.buurtcampus-oost.fdnd.nl/api/v1/stekjes')
  const data = await fetch (url).then ((response)=> response.json()) 
  res.render('index2', data)
})

```

### Integreren

***

Voor het integreren heb ik mijn website gecommit en gepusht naar GitHub. Vervolgens heb ik een account gemaakt op het online-platform cyclic.sh. Hier heb ik mijn repository geconnect om mijn website te publiceren. Hierna heb ik mijn website geopend in de browser en gecheckt of alles werkt. Daarna heb ik deze url geplakt in mijn repositroy op GitHub.



### Testen

***
