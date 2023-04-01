## 📯 Analyse
Samen met een aantal andere studenten zijn we in gesprek gegaan met Milan in de tafeltennis ruimte en met Tom doormiddel van een videogesprek. De opdracht is duidelijk gemaakt en we hebben de kans gehad om vragen te stellen om vanuit daar een debriefing te schijven. [Hier](https://github.com/Knetters/server-side-rendering/wiki/Debriefing) is mijn debriefing te vinden. Er zijn twee user story's beschikbaar voor ons. Dit zijn:

> #14 As a commentator I want to be able to see the basic details about a single game I will be commentating on, so that I can prepare in advance

> #17 As a commentator I want to be able to see information about a player, so I can enrich my commentary during the live stream.

Ik heb er voor gekozen om ze allebei te gaan uitwerken maar mijn eerste focus ligt op nummer 14.

Er is ook een video meegeleverd met het huidige systeem waar de opdrachtgever mee werkt. Hieruit heb ik wat informatie kunnen halen. Dit is een screenshot van het systeem wat momenteel gebruikt wordt.

![Screenshot_3](https://user-images.githubusercontent.com/60781257/224022994-fc2ec82d-b868-4ea9-8f8f-fe7374c1fc2d.png)

Ik ben van plan om een one page dashboard te maken met real time informatie. Ik wil zo veel mogelijk data inladen zodat dat later in de applicatie niet hoeft.

## 📯 Ontwerpen
Het ontwerpen was een uitdaging. Dit is omdat je best veel real time informatie wil laten zien op één scherm. Hoe doe je dit nu het beste? Ik had van het huidige systeem een screenshot gemaakt zodat ik wist welke onderdelen ik zou moeten toevoegen in mijn ontwerp. Spelers, score en een overzicht. Je moet natuurlijk onderscheid kunnen maken van de twee teams en je wil in één oogomslag kunnen zien wat waar gebeurt en hoe het spel verloopt.

Ik heb gekozen een grid te gebruiken waar ieder vakje een eigen functie heeft. Hier is een digitale tekening van mijn ontwerp:

![Screenshot_1](https://user-images.githubusercontent.com/60781257/224022989-6c1cccb4-706e-4bd4-b004-8755df8d90ac.png)

## 📯 Bouwen
Omdat ik zin had in het project was ik al best snel begonnen met bouwen. Via een website heb ik het grid wat ik had ontworpen in code vertaald zodat ik het kon gebruiken in mijn EJS bestand. 

![image](https://user-images.githubusercontent.com/60781257/225567100-1bdb411a-0714-4251-8594-d5d2e0f34992.png)

Het opzetten van een goed Node.js bestand gaat makkelijker. In package.json moest ik `"type": "module",` neerzetten zodat de packages gebruikt konden worden. Daarna heb ik `"start": "node app.js",` veranderd in `"start": "node index.js",`. Ik had natuurlijk ook mijn index.ejs in app.ejs kunnen veranderen maar dit leek me prima.

Al snel schreef ik een loop om de spelers in de grid te zetten. Omdat je twee teams hebt heb je ook twee sets aan spelers. Dit onderscheid kan je vinden in de api. De regel `<% data1.team1Players.forEach(player => { %>` laat de spelers van team één zien en `<% data1.team2Players.forEach(player => { %>` de spelers van team twee.

### Meerdere API's

Wanneer ik de score in EJS wilde laten zien moest ik een tweede api meesturen naar de view. Ik heb een tijd zitten proberen het te laten werken tot dat ik een antwoord op stack overflow zag.

Hier geef je de api's aan die je wil fetchen:
```js
const urls = [
  'https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943.json',
  'https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943/statistics.json',
];
```

Hier worden ze gecombineerd:
```js
app.get('/', async function (request, response) {
  const [data1, data2] = await Promise.all(urls.map(fetchJson));
  const data = {data1, data2};
  response.render('index', data);
});
```

Zo kan je in de view data ophalen doormiddel van `data1.player` en ``data2.score` te schrijven. Heel handig. Er is ook nog ruimte voor een derde, vierde, vijfde enz.

### Bericht in discord

![image](https://user-images.githubusercontent.com/60781257/229279291-05510c3d-ba22-41b2-8190-62bde174e949.png)

Iets waar ik dacht dat ik lang mee bezig zou zijn maar wat enorm erg meeviel was het maken van de score:

![image](https://user-images.githubusercontent.com/60781257/225570428-c28bf60f-988e-44a3-9242-f96a05a5a5e8.png)

Er zit best veel logica in en eerst snapte ik niet helemaal hoe het in elkaar zat. Het zit zo; Wanneer team 1 een punt maakt als ze offensief spelen wordt de kleur donker groen. Als ze een punt maken terwijl ze verdedigen wordt de kleur light groen. Als team 1 een punt verliest wanneer ze verdedigen wordt de kleur donker rood en als team 1 verliest wanneer ze offensief spelen wordt de kleur licht rood. Dit is het zelfde voor team 2 natuurlijk.

Met een hoop if else statements heb ik dit werkend gekregen. Ik ben er van overtuigt dat dit makkelijker kan maar zo werkt het voor nu goed:

```ejs
<% data2.scoredPoints.forEach(point => { %>
    <% if (point.scored === point.team1Name) { %>
        <% if (point.team1OorD === "O") { %>
            <tr class="score-info-team-1 dark-green">
                <td><%= point.team1Passes %></td>
                <td><%= point.team1Turnovers %></td>
                <td><%= point.team1OorD %></td>
            </tr>
        <% } else {%>
            <tr class="score-info-team-1 green">
                <td><%= point.team1Passes %></td>
                <td><%= point.team1Turnovers %></td>
                <td><%= point.team1OorD %></td>
            </tr>
        <% } %>
    <% } else { %>
        <% if (point.team1OorD === "D") { %>
            <tr class="score-info-team-1 dark-red">
                <td><%= point.team1Passes %></td>
                <td><%= point.team1Turnovers %></td>
                <td><%= point.team1OorD %></td>
            </tr>
        <% } else {%>
            <tr class="score-info-team-1 red">
                <td><%= point.team1Passes %></td>
                <td><%= point.team1Turnovers %></td>
                <td><%= point.team1OorD %></td>
            </tr>
        <% } %>
    <% } %>
<% }) %>
```

Ik wil het vlak waar de puntentelling wordt bijgehouden graag veranderen in een speler info vak wanneer de gebruiker op een speler kaartje klikt. Ik heb aan de client kant al de JavaScript geschreven met een mooie animatie er in. Later ben ik van plan dit samen te voegen met de /playerInfo

## 📯 Testen
Ik wilde graag nog even een /playerinfo pagina maken puur omdat ik wilde weten hoe het werkt. Ik heb naar de code van Justus gekeken die hij heeft gemaakt aan het begin van dit project. We hebben een api gekregen voor speler info van de speler met het Id 8607. Wanneer je op de speler klikt met dat Id (Pete Phuller) dan krijg je zijn speler informatie te zien. Dit gebeurt echter alleen als je op het speler kaartje van Pete klikt en anders krijg je een hele lange enge error. Ik zat een tijdje met de error en toen kwam ik er achter dat je alleen maar op het speler kaartje van Pete kan klikken omdat alleen daar een api voor gemaakt is met zijn Id. 

Er zit nu een if statement in de /playerinfo zodat er geen lange error ontstaat als er geen data is:
```
<% if (Object.keys(data).length === 0) { %>
    <p>No data available.</p>
<% } else { %>
    <% data.forEach(info => { %>
        <h3 id="title"><%= info.title %></h3>
        <p id="answer"><%= info.content %></p>
    <% }) %>
<% } %>
```

Ik had ook een probleempje met Cyclic. Blijkbaar is localhost minder gevoelig voor hoofdletters en cyclic meer. Ik had mijn route playerinfo met een kleine lekker i geschereven. Het bestand heet playerInfo met een grote letter i. Wanneer ik hem run in localhost werkt alles prima maar op de live server van cyclic kreeg ik een foutmelding dat de view helemaal niet bestond. Heel typisch.

## 📯 Integreren
Omdat mijn website met node.js gemaakt is kan GitHub pages niet de website correct inladen. Doormiddel van [Cyclic](https://app.cyclic.sh/#/ ) wordt `npm start` in de serveromgeving uitgevoerd en kan je de website bekijken!