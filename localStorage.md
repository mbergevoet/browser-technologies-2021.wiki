# Onderzochte websites
* [Albert Heijn](https://www.ah.nl/)
* [HvA](https://www.hva.nl/)
* [Snackbar Grillroom Lotus](https://bestellen.de-lotus.nl/)

# Waarom niet `localStorage` gebruiken problemen kan zijn
localStorage (en ook Cookies) zorgen er voor dat de browser dingen kunnen onthouden. Dat is erg handig want dat betekent dat je browser je voorkeuren van een website kan onthouden of hoeveel dingen je in je winkelmandje hebt zitten. Dat scheelt jou als gebruiker een hoop gedoe en maakt websites soms ook minder zwaar omdat er allerlei dingen niet geladen hoeven te worden.

# `localStorage` uitschakelen
Eerst moest ik natuurlijk uitvinden hoe je `localStorage` uitschakelt. Als je in de instellingen van Chrome gaat naar het tabje _Privacy en beveiliging_ kom je terecht bij Cookies instellingen.

<img src="https://i.imgur.com/l8E1zU9.png" />

Daar kies je voor de optie "Alle cookies blokeren". Hiermeer blokkeer je Cookies en al je _Session Storage_ maar ook `localStorage`. 

<img src="https://i.imgur.com/RU62jNA.png" />

Door `localStorage` op deze manier uit te schakelen is het wel lastig te testen welke dingen werken op alleen `localStorage` omdat ik ook meteen alle cookies uitschakel.

# Gevolgen uitschakeling

## Albert Heijn
Als eerste teste ik het op de website van Albert Heijn. Hier lijkt het uitschakelen van `localStorage` **geen** effect te hebben. De manier waarop het winkelmandje van de webwinkel werkt is waarschijnlijk met cookies want als ik deze verwijder gaan de items die ik al in mn winkelmandje had gedaan weg. En ik denk ook niet dat de manier waarop ze allen producten opvragen geen gebruik wordt gemaakt van `localStorage`.
## HvA
Op de website van de HvA lijkt ook alles nog te werken als ik `localStorage` uitschakel. Het zelfde geldt voor de Snackbar website, daar kan ik ook van alles in het winkelmandje zetten en het werkt nog steeds. Waarschijnlijk ook omdat ze allebei gebruik maken van Cookies om je inlog status en winkelwagen in op te slaan. <br>
<br>

# Potentiële oplossing als `localStorage` niet werkt
Een heel simpel antwoord, Cookies. Het nadeel is wel dat je in Cookies veel minder data kan opslaan en dat ze na verloop van tijd ook verlopen. Bij `localStorage` is dat niet het geval. En als Cookies ook niet werken is het simpel weg niet mogelijk om data op te slaan in de browser.

**Bronnen:**
* [Bron 1](https://superuser.com/questions/298922/chrome-chromium-disable-html5-localstorage-and-databases-for-all-webpages-or)
* [Bron 2](https://www.youtube.com/watch?v=XSfTz9SZjTM)
* [Bron 3](https://css-tricks.com/localstorage-examples/)