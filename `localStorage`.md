# Onderzochte websites
* [Albert Heijn](https://www.ah.nl/)
* [HvA](https://www.hva.nl/)
* [Snackbar Grillroom Lotus](https://bestellen.de-lotus.nl/)

# Waarom niet `localStorage` gebruiken problemen kan zijn

# `localStorage` uitschakelen
Eerst moest ik natuurlijk uitvinden hoe je `localStorage` uitschakelt. Daarbij heb ik een bron gebruikt. Maar die was al wat veroudert dus ben ik zelf op onderzoek gegaan in de chrome dev tools. Onder het tabje _Application_ vond ik de kopjes _Storage_. Door dar op te klikken kreeg ik een hoop checkboxes die ik aan of uit kan klikken. Ook is er een kopje met `localStorage`. Daar kun je het niet uitzetten maar wel bekijken of de website waarop je op dat moment op zit al bestanden in je `localStorage` heeft gezet. <br>
<br>
In de afbeelding hier onder kun je zien waar de optie zit om `localStorage` uit te zetten met in dit geval ah.nl als voorbeeld.
<p align="center">
  <img src="https://i.imgur.com/5k6FTu9.png" />
</p>

# Gevolgen uitschakeling
Als eerste teste ik het op de website van Albert Heijn. Hier lijkt het uitschakelen van `localStorage` **geen** effect te hebben. De manier waarop het winkelmandje van de webwinkel werkt is waarschijnlijk met cookies want als ik deze verwijder gaan de items die ik al in mn winkelmandje had gedaan weg. En ik denk ook niet dat de manier waarop ze allen producten opvragen geen gebruik wordt gemaakt van `localStorage`. <br>
<br>
Op de website van de HvA lijkt ook alles nog te werken als ik `localStorage` uitschakel. Het zelfde geldt voor de Snackbar website, daar kan ik ook van alles in het winkelmandje zetten en het werkt nog steeds. Waarschijnlijk ook omdat ze allebei gebruik maken van Cookies om je inlog status en winkelwagen in op te slaan. <br>
<br>
Ik denk dat er maar weinig websites zijn die `localStorage` gebruiken 

# Potentiële oplossing als `localStorage` niet werkt
Een heel simpel antwoord, Cookies. Het nadeel is wel dat je in Cookies veel minder data kan opslaan en dat ze na verloop van tijd ook verlopen. Bij `localStorage` is dat niet het geval. En als Cookies ook niet werken is het simpel weg niet mogelijk om data op te slaan in de browser.

**Bronnen:**
* [Bron 1](https://superuser.com/questions/298922/chrome-chromium-disable-html5-localstorage-and-databases-for-all-webpages-or)
* [Bron 2](https://www.youtube.com/watch?v=XSfTz9SZjTM)
* [Bron 3](https://css-tricks.com/localstorage-examples/)