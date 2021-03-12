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

Als eerste teste ik het op de website van Albert Heijn. Omdat Cookies ook uit staan krijg je gelijk een Cookies accepteren popup die je niet weg krijgt door hem te accepteren. Alleen door het te weigeren gaat hij weg. <br>
![AH Cookies](https://i.imgur.com/ss3Q8fg.png)
<br>
Als je daarna de popup weg krijgt en dingen in je winkelmandje doet en daarna de pagina refresht verdwijnen die dingen weer. De website blijft opzich wel gewoon werken maar je kan hem dus niet meer refreshen.

## HvA

Op de website van de HvA lijkt ook alles nog te werken als ik `localStorage` uitschakel. Maar ook hier weer zodra je wilt inloggen op MijnHvA kan het zijn dat de browser niet onthoudt dat je bent ingelogd. 

## Snackbar

Voor de snackbar geldt het zelfde als Albert Heijn. Je keuzes op de website worden niet onthouden als je de pagina refresht. Het gaat eigenlijk al aan he begin van het bestellingsproces fout. Je moet je adres selecteren om te laten bezorgen of de ophaal locatie selecteren. Maar omdat dat de pagina opnieuw laad en het menu te voorschijn zou moeten komen op basis van of je locatie is goed gekeurd kan je dus nooit een bestelling plaatsen. Dat breekt de website eigenlijk compleet. <br>

![Bezorgen](https://i.imgur.com/ITbxqsY.png)
![Afhalen](https://i.imgur.com/2vdqDnE.png)

# Potentiële oplossing als `localStorage` niet werkt
Een heel simpel antwoord, Cookies. Het nadeel is wel dat je in Cookies veel minder data kan opslaan en dat ze na verloop van tijd ook verlopen. Bij `localStorage` is dat niet het geval. En als Cookies ook niet werken is het simpel weg niet mogelijk om data op te slaan in de browser. Dus een primitieve manier is dan om de pagina niet te refreshen om te voorkomen dat de browser dingen vergeet. 

**Bronnen:**
* [Bron 1](https://superuser.com/questions/298922/chrome-chromium-disable-html5-localstorage-and-databases-for-all-webpages-or)
* [Bron 2](https://www.youtube.com/watch?v=XSfTz9SZjTM)
* [Bron 3](https://css-tricks.com/localstorage-examples/)