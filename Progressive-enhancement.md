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
	<span>Jouw beoordeling:</span>
	<input type="radio" id="star1" name="star"><label for="star1"></label>
	<input type="radio" id="star2" name="star"><label for="star2"></label>
	<input type="radio" id="star3" name="star"><label for="star3"></label>
	<input type="radio" id="star4" name="star"><label for="star4"></label>
	<input type="radio" id="star5" name="star"><label for="star5"></label>
</form>
``` 
<img width="441" alt="Screenshot 2024-04-01 at 3 46 36 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/8479586a-64ab-431f-a513-3d310ca0a0e3">

<img width="800" alt="Screenshot 2024-04-01 at 3 33 31 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/55cfeea4-c762-414b-ba24-dd341a28fdfe">

`radio` wordt ondersteund door alle browsers. Bij hele oude opera doet hij het niet maar het ophalen van de website doet het daar ook niet dus daar hoeven we ons geen zorgen over te maken.

### CSS laag 2
```CSS
span{
	width: 100vw;
}

form{
	display: flex;
	flex-flow: row wrap;
	align-items: center;
}

.rating{
	transform: rotateY(180deg);
}

@suports (content: url)
        input{
	     display: none;
        }
}

label{
	width: 50px;
	height: 50px;
	cursor: pointer;
	content: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798zM16 23.547l-6.983 3.671 1.334-7.776-5.65-5.507 7.808-1.134 3.492-7.075 3.492 7.075 7.807 1.134-5.65 5.507 1.334 7.776-6.983-3.671z"></path></svg>');
}

.star:hover ~ label,
.star:checked ~ label{
	content: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><path fill="%2366E5BF" d="M32 12.408l-11.056-1.607-4.944-10.018-4.944 10.018-11.056 1.607 8 7.798-1.889 11.011 9.889-5.199 9.889 5.199-1.889-11.011 8-7.798z"></path></svg>');
}
```

https://github.com/zoepje/progressive-enhancement/assets/144004461/f48659d4-609f-410e-bc2e-77cc5bad719f

Ik heb ook een beetje de HTML aangepast, zo heb ik een `div class="rating"` om de inputs gedaan en ik heb de inputs van 5 naar 1 nu staan ipv 1 naar 5. Dit heb ik gedaan omdat anders het `:checked` verkeerd om werkte. Alle selectors die ik gebruik in mijn CSS zijn goed ondersteund door browsers. De focus state is nu wel helaas weg.

### CSS laag 3
Focus fixen. Dit kun je misschien doen door de inputs achter de labels te laten schuilen. En labels met cijfers toe te voegen als de content labels het niet doen.

# Favorieten picker
Een picker geeft je verschillende opties waaruit je kunt kiezen.

## Schets
<img width="500" alt="Fav schets" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/06936fc1-79d4-4854-bacc-eb9d1421d9b7">

## Breakdown schets
<img width="500" alt="Fav breakdown" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/40b0a21b-8356-42d2-821d-4de9dcd916a2">

## Tests
### HTML laag 1
```HTML
<form>
	<label>
		<input list="docenten" id="favoriete-docent" name="favoriete-docent">
	</label>
	<datalist id="docenten">
		<option value="Berat Zekaj"></option>
		<option value="Charley Muhren"></option>
		<option value="Cyd Stumpel"></option>
		<option value="Dorien Drees"></option>
		<option value="Joost Faber"></option>
		<option value="Justus Sturkenboom"></option>
		<option value="Koop Reijnders"></option>
		<option value="Krijn Hoetmer"></option>
		<option value="Sanne 't Hooft"></option>
		<option value="Suus ten Voorde"></option>
	</datalist>

	<label>
		<input type="color" list="kleur" id="favoriete-kleur" name="favoriete-kleur" value="#A675F5">
	</label>
	<datalist id="kleur">
		<option value=#A675F5></option>
		<option value=#050542></option>
		<option value=#66E5BF></option>
		<option value=#FFFC86></option>
	</datalist>
</form>
```

https://github.com/zoepje/progressive-enhancement/assets/144004461/59a172e3-f5ff-4b13-9298-770ada500eb1

<img width="800" alt="Screenshot 2024-04-01 at 7 16 16 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/5a6167f8-706c-4ee9-b6a3-b3efdf1f2401">

<img width="800" alt="Screenshot 2024-04-01 at 7 16 49 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/15c5915b-88aa-475b-a138-f2aa4c04f2b4">

`datalist` en `input type color` zijn niet ondersteund bij oudere browsers en worden ze gemaakt to text inputs zonder opties. 

<img width="441" alt="Screenshot 2024-04-01 at 7 26 52 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/fc4f5f05-cba3-4e51-aceb-7bb5747db6c3">


De datalist van kleuren wordt op firefox niet weergegeven.

<img width="591" alt="Screenshot 2024-04-01 at 7 28 58 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/fa8e9cf9-8921-403e-8a99-8a6b7b3a88af">

### CSS laag 2
```CSS
input{
	field-sizing: content;
}

#favoriete-kleur{
	position: relative;
	z-index: 1;
	width: 800px;
	height: 300px;
	appearance: none;
	border: none;
	background-color: transparent;
	border-radius: 1rem;
}

#favoriete-docent{
	position: absolute;
	z-index: 2;
	top: 220px;
	left: 300px;
	margin: auto;
}
```

https://github.com/zoepje/progressive-enhancement/assets/144004461/5332e0b0-69b2-4c2c-91bc-10c572f22781

`field-sizing` werkt alleen nog maar op chrome. Als de browser het niet kent wordt gewoon de standaard grote meegegeven.

<img width="838" alt="Screenshot 2024-04-01 at 8 23 35 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/cad8218a-ae68-41d5-877c-ec26e59fe9cb">


<!----- # Carrousel
Een carrousel bestaat uit verschillende items die naast elkaar worden weergegeven, waarbij je de mogelijkheid hebt om naar links en rechts te scrollen of gebruik te maken van knoppen om naar het volgende/vorige item te gaan. 

## Schets
<img width="500" alt="" src="">

## Breakdown schets
<img width="500" alt="" src=""> ------>

