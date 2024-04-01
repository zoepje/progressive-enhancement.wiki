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

<img width="400" alt="Screenshot 2024-04-01 at 1 24 38 PM" src="https://github.com/zoepje/progressive-enhancement/assets/144004461/8f4392cd-dd9b-4225-b970-9527d8518b71">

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



# Switch control
# Mobiel menu
## Schets
<img width="500" alt="" src="">

## Breakdown schets
<img width="500" alt="" src="">

# Rating
# Favorieten picker

# Carrousel
Een carrousel bestaat uit verschillende items die naast elkaar worden weergegeven, waarbij je de mogelijkheid hebt om naar links en rechts te scrollen of gebruik te maken van knoppen om naar het volgende/vorige item te gaan. 

## Schets
<img width="500" alt="" src="">

## Breakdown schets
<img width="500" alt="" src="">

# File upload met preview
# Tabbladen
