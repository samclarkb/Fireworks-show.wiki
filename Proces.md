## Week 1:
Ik heb gekozen voor de vuurwerk show opdracht, omdat ik denk veel te kunnen leren tijdens deze opdracht. Tot nu toe heb ik CSS alleen gebruikt voor 'saaie' en 'standaard' dingen. Daarmee bedoel ik: positionering, kleur, lettertype, media queries. 

Met deze opdracht hoop ik meer van de volgende dingen te leren:
- keyframes
- type selectors
- clip path / vormpjes maken
- interactie met CSS

Na een korte brainstormsessie kwam ik op het idee om naast het vuurwerk ook een uitgebreide achtergrond te maken. Op deze manier verdeel ik mijn focus op meerdere aspecten en hoop ik zo mijn kennis te verbreden. Ik heb naar de docent ook uitgesproken dat ik mij wil focussen op de achtergrond en het vuurwerk, dit leek hij een goed plan te vinden.

Deze afbeelding gebruik ik als voorbeeld voor mijn achtergrond:

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/inspiratie.png" width="500">

Een van de eerste dingen waarmee ik aan de slag ben gegaan zijn de sterren. Ik hoorde mijn docent (Vasiles) het hebben over randomizing d.m.v. pseudo classes. Omdat ik van plan was om een klein sterren stelsel in mijn achtergrond te implementeren, klonk dit voor mij als nuttige info. Ik ben naar Vasilis gegaan voor een uitleg over hoe je een pseudo willekeurig sterren stelsel kan maken.

De onderstaande code laat zien hoe je doormiddel van pseudo classes een zogenaamd willekeurige volgorde van elementen kan maken.

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/randomizing.png" width="500">

Het resultaat:

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/pseudoResultaat.png" width="1000">


## Week 2:

Voor de berg in het landschap heb ik een driehoek nodig. Na het volgen van de mini cursus over vormpjes maken van Sanne, leek mij conic-gradient het meest geschikt hiervoor. De conic-gradient is een vorm waarin er een gradient loopt om het middenpunt.

De onderstaande code maakt het mogelijk om een driehoek te maken.

`background: conic-gradient(at 50% 50%,transparent 135deg,green 0,green 225deg, transparent 0);`

Door _at 50% 50%_ te gebruiken zorg ik ervoor dat de gradient om het midden van de vierkant loopt. De eerste value staat voor de lengte en de tweede value staat voor de breedte. Vervolgens snijd ik het driehoek uit. Door  _transparent 135deg_ te gebruiken snijd ik de rechter kant van de driehoek uit. Omdat het start punt de top van het midden is heb ik 135deg (45 + 90) nodig om het rechter stuk uit te snijden. 

Deze week liep ik ook tegen een vervelende bug aan. Doordat de berg van de weerspiegeling meer ruimte innam dan de 100vh van de body, kreeg ik een lelijke witruimte aan de onderkant van de pagina (zie onderstaande foto). Na een tijdje met dit probleem gezeten te hebben, wees een klasgenoot (Danny) mij erop dat ik overflow zou kunnen gebruiken. Na mij hierin verdiept te hebben ben ik met een oplossing gekomen. Door overflow-y: hidden en 100vh op de container te zetten zorg je er in deze situatie voor dat het niet mogelijk is om te scrollen.

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/overflow.png" width="500">

(Deze foto is op een later moment gemaakt, omdat ik vergeten was om hier een foto van te maken)



## Week 3:
Nu mijn achtergrond bijna af is, ben ik van plan om deze week te beginnen aan het vuurwerk. 

Ik ben begonnen met het zoeken van 

Deze week ben ik veel tijd verloren aan het maken van een SVG die uiteindelijk niet bruikbaar bleek te zijn. Het witte gedeelde (berg top) van de onderstaande afbeelding had ik in Inkscape gemaakt. Vervolgens heb ik het path van de SVG overgenomen en in mijn CSS bestand gezet. Het eerste probleem waar ik tegen aan liep was het canvas grootte waarin de illustratie stond. Ik heb in het verleden veel met png's gewerkt en daar maakt de canvas grootte niks uit, omdat een PNG een illustratie pakt zonder het canvas. Bij een SVG is dat niet het geval, alleen wist ik dit niet. Uiteindelijk ben ik er niet achtergekomen hoe je een SVG path in CSS kan schalen, dus ben ik overgegaan op een 'normaal' clip-path. 

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/BergTopMislukt.png" width="500">

Ik merkte dat mijn CSS file ten opzichte van mijn medestudenten erg lang begon te raken. Nu vind ik dat niet per se erg, maar ik begon ook het overzicht binnen het CSS bestand een beetje kwijt te raken. Wegens deze reden heb ik me verdiept in custom properties. Ik maak veel gebruik van polygon's en omdat ieder coördinaat van een polygon één regel in beslag neemt, heb ik voor iedere polygon die ik meer dan één keer gebruik een custom property aangemaakt.

Dit ziet er als volgt uit:

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/customProperties.png" width="500">

Ik heb deze week ook de sommige sterren laten flikkeren. Ik heb dit resultaat behaald door wederom pseudo classes te gebruiken. Door de pseudo classes creëer ik een, op wat lijkt willekeurige, tijdlijn van flikkerende sterren. Ik heb één 'sterrenAnimatie' keyframe aangemaakt en die heb ik meerdere keren aangeroepen. Door per pseudo class van animation-delay en animation-time te veranderen krijg je het willekeurige effect.

``` CSS
body > div > div:first-of-type ul li:nth-of-type(4n) {
	width: 0.05vw;
	height: 0.05vw;
	transform: translate(1200% 800%);
	animation: sterrenAnimatie 1.75s ease-in-out infinite;
	animation-delay: 0.25s;
}

body > div > div:first-of-type ul li:nth-of-type(5n) {
	width: 0.2vw;
	height: 0.2vw;
	animation: sterrenAnimatie 2s ease-in-out infinite;
	animation-delay: 0.6s;
	transform: translate(700%, -1000%);
}
``` 


## Week 4:
In de laatste week heb ik één dag de tijd genomen om mijn code door te nemen en twee finishing touches toe te voegen. Ik heb mijn code door genomen (met name de CSS file) om te kijken of ik het allemaal nog wel begreep, gelukkig was dit het geval. Ik heb hier en daar wel nog wat code comments toegevoegd om het voor andere wat leesbaarder te maken. Omdat ik binnen de CSS file alleen maar gebruik maak van type selectors, was het niet duidelijk welk stukje CSS code bij welk deel van de HTML hoorde. Wegens deze rede heb ik boven ieder code blok (CSS) en code comment geplaatst over waar het stuk overgaat.

Wat de finishing touches betreft heb ik en toggle button van de input gemaakt en heb ik het vuurwerk in het water weten te laten reflecteren. Voor het uiterlijk van het weerspiegelende vuurwerk heb ik het vuurwerk wat kleiner gemaakt en de opacity omlaag gebracht. Het enige wat er veranderd qua keyframes is de locatie van het vuurwerk. De locatie heb ik aangepast door transform: translate te gebruiken.

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/vuurwerkWeerspiegeling.png" width="800">

Nadat ik het voor elkaar had gekregen om het vuurwerk te laten reflecteren in het water, moest ik ook de vuurpijlen laten reflecteren. al gauw liep ik tegen een probleem op (zie afbeelding hieronder).
Zoals je ziet vloog de vuurpijl over de weerspiegelende bergen. Dit had ermee te maken dat de vuurpijl lager in de DOM staat dan dat de omringende bergen staan. Na een tijdje klooien kwam ik tot de oplossing om een extra coördinaat aan de keyframes toe te voegen. 

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/pijlWeerspiegeling.png" width="300">

``` CSS
@keyframes luchtInWeeerspiegeling2 {
	0%,
	45% {
		transform: translate(40vw, -17vw);
		opacity: 0;
	}
	50% {
		opacity: 0;
	}
	95% {
		transform: translate(40vw, -1.75vw);
		opacity: var(--weerspiegeling);
	}
	96%,
	100% {
		transform: translateY(40vw, -1.75vw);
		opacity: 0%;
	}
}
```

Om de input wat meer op te laten vallen heb ik er een toggle button van gemaakt:

<img src="https://github.com/samclarkb/Fireworks-show/blob/main/images/toggleButton.png" width="300">



