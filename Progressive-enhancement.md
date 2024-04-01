# Veelgestelde vragen
Een FAQs is in zijn core gewoon een vraag met daaronder het antwoord op die vraag.

## Schets
<img width="500" alt="FAQs schets" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/5a24b075-eb5b-4c1b-9ee9-426618b3b812">

## Breakdown schets
<img width="500" alt="FAQs breakdown" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/2e8beb5d-e983-4b50-a097-fa241e339fe3">

## Tests
### HTML laag 1
```HTML
<details>
   <summary>Wat is frontend development?</summary>
   <p>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.</p>	
</details>

<details>
   <summary>Moet ik al kunnen coderen?</summary>
   <p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.</p>
</details>

<details>
   <summary>Wat is een Associate Degree?</summary>
   <p>Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot ‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve, toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development, interactieontwerp en digitaal visueel ontwerp.</p>
   <p>Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding Communication and Multimedia Design (CMD).</p>
</details>

```

<img width="600" alt="details canIuse" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/b407bc7d-4469-4eef-b950-f70a3550dd11">

`details` en `summary` worden goed ondersteund door browsers. En ziet er zo uit als het ondersteund word:

https://github.com/zoepje/progressive-enhancement/assets/144004461/46e14a56-c455-4029-9160-accebd7f575b



Of het ziet er zo uit als het niet ondersteund word:

<img width="800" alt="Screenshot 2024-04-01 at 1 25 57 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/7ea19787-9f12-41eb-88a7-e4adad63c02a">

Zoals je kunt zien als het niet ondersteund word word alles gewoon onder elkaar weergegeven.

### CSS laag 2
```CSS
details{
	margin: 2em 1em;
	padding: 10px;
	width: fit-content;
	border: 1px solid black;
	border-radius: .5rem;
	max-width: 30em;
}

summary{
	list-style-type: '+';
        cursor: pointer;
}

details[open] summary{
	list-style-type: 'x';
}
			
details[open]:nth-of-type(1){
	background-color: var(--green);
}

details[open]:nth-of-type(2){
	background-color: var(--purple);
}

details[open]:nth-of-type(3){
	background-color: var(--yellow);
}
```
https://github.com/zoepje/progressive-enhancement/assets/144004461/c5b3ad67-299b-4bf3-8772-f27ebf203e4d

Als de browser `details` en `summary` support dan doet grotendeels van de opmaak het gewoon. Behalve `list-style-type: '+';` deze werkt niet op Safari. Daar word de standaard `list-style-type` van details gebruikt.

https://github.com/zoepje/progressive-enhancement/assets/144004461/37689e4d-a3f6-466b-ad63-e4157bce91ec


Als de browser `details` en `summary` niet support dan komt het erzo uit te zien:

<img width="500" alt="Screenshot 2024-04-01 at 2 00 54 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/f8812c09-9c5f-49e8-895e-7d22992c523e">

### CSS laag 3
```CSS
details:nth-of-type(1){
	background-color: var(--green);
}

details:nth-of-type(2){
	background-color: var(--purple);
}

details:nth-of-type(3){
	background-color: var(--yellow);
}

@supports selector(details[open]){
	details:nth-of-type(n+1){
		background-color: white;
	}

	details[open] summary{
		list-style-type: 'x';
	}

	details[open]:nth-of-type(1){
		background-color: var(--green);
	}

	details[open]:nth-of-type(2){
		background-color: var(--purple);
	}

	details[open]:nth-of-type(3){
		background-color: var(--yellow);
	}
}
```
Met `@supports selector` zorg ik ervoor dat de browsers kijkt of hij `details[open]` ondersteund zo ja gebruik dan de opmaak die er in staat. Zo niet dan gebruikt hij de opmaak die erboven staat. Hierdoor hebben ook de browsers die niet `details` ondersteunen leuke kleurtjes.

<img width="517" alt="Screenshot 2024-04-01 at 2 28 28 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/c782fc0f-b178-48ff-bacc-3abdbe79cbcf">

# Rating
Een rating is een nummer die de gebruiker kan doorgeven aan de websitebeheerder.

## Schets
<img width="500" alt="Rating schets" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/f3c736a2-a038-4a69-b33b-10ac49a7b160">

## Breakdown schets
<img width="500" alt="Rating breakdown" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/a8193efd-5682-4a11-9819-2b3c9d6d7294">

Voor de input kan ik verschillende types gebruiken `checkbox`, `radio` & `range`. Ik denk dat `radio` de beste optie is omdat je maar 1 kan selecteren je klik niet elke ster apart aan om 3 sterren te geven wat je zou moeten doen met `checkbox`. En `range` gebruik je als de exacte waarde niet belangrijk is en dit is niet het geval bij een rating.

## Tests
### HTML laag 1
```HTML
<form method="post">
	<label>Jouw beoordeling:
		<input type="radio" id="1" name="star">
		<input type="radio" id="2" name="star">
		<input type="radio" id="3" name="star">
		<input type="radio" id="4" name="star">
		<input type="radio" id="5" name="star">
	</label>	
</form>
``` 
<img width="441" alt="Screenshot 2024-04-01 at 3 46 36 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/8479586a-64ab-431f-a513-3d310ca0a0e3">

<img width="800" alt="Screenshot 2024-04-01 at 3 33 31 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/55cfeea4-c762-414b-ba24-dd341a28fdfe">

`radio` wordt ondersteund door alle browsers. Bij hele oude opera doet hij het niet maar het ophalen van de website doet het daar ook niet dus daar hoeven we ons geen zorgen over te maken.

### CSS laag 2
```CSS

```

# Favorieten picker
## Schets
<img width="500" alt="" src="">

## Breakdown schets
<img width="500" alt="" src="">


# Carrousel
Een carrousel bestaat uit verschillende items die naast elkaar worden weergegeven, waarbij je de mogelijkheid hebt om naar links en rechts te scrollen of gebruik te maken van knoppen om naar het volgende/vorige item te gaan. 

## Schets
<img width="500" alt="" src="">

## Breakdown schets
<img width="500" alt="" src="">

