# Routing

Zoals gezegd in de analysefase gebruik ik SvelteKit als framework voor de Routing. Dit werkt op een filestructuur, wat betekent dat de mappen in de Routing map niet alleen voor de IDE handig zijn, maar ook voor de Routing. Dit betekent dat er geen CRUD functies meer nodig zijn, aangezien SvelteKit dit voor jou doet voor iedere Route. Door gebruik te maken van dynamic Routing hoef ik maar één project Route te maken, waarin vervolgens de nodig content geplaatst word.

# Headless CMS

Content Management System zonder frontend. De content wordt vanuit Prismic aangeleverd via een API en de lokale Slicemachine. Hierin verdeel ik mijn project, zodat ik deze onderdelen (Slices) flexibel kan gebruiken voor de paginaverdeling met binnen Prismic. Ik had nog niet eerder gewerkt met een CMS, waardoor de leercurve best stijl is. Ook heb ik soms foutmeldingen als "could not find a component for slice type", waardoor ik niet alleen de Slice maar de gehele pagina uit Prismic moest verwijderen. Misschien zie ik iets over het hoofd, maar dit leek mij een bugje. Ook kan ik maar weinig externe (goede) bronnen vinden over het gebruik met Prismic, buiten de officiële Prismic bronnen. Ik weet nog niet zo goed wat ik van deze headless cmsen vind, maar misschien als ik me er wat meer in thuis voel er positiever over kan worden.

# Projecten lijst

In mijn portfolio zonder Prismic had ik een lijst van een aantal projecten op de homepagina. Om dit met Prismic te maken heb ik een content relationship field gebruikt. Deze link naar een ander document, in dit geval een project. Maar ik kreeg alleen de daadwerkelijke relation terug als json object. Ik had nog de titel en afbeelding nodig om deze op de homepagina te tonen. In het skateboards project van Joost had ik al iets gezien over fetchLinks en vermoedde dat hier de crux zat. Joost heeft mij wat meer toelichting gegeven, waarna ik een in plaats van een Page type Project, een Custom type project had aangemaakt. Verder heb ik een slice opgebouwd met een content relationship field, waarin projecten staan. In `+page.server.js` van de homepage heb ik de `getByUID` uitgebreid naar:

```JS
const document = await client.getByUID('home', 'home', {'fetchLinks': ['project.title', 'project.hero_image']})
``` 

Nu kan ik een lijst tonen met geselecteerde projecten op de homepagina, die linkt naar het betreffende project.