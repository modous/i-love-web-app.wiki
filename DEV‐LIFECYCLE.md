Welcome to the i-love-web-app wiki!

# Analyseren

## Opdracht
Voor deze opdracht wil ik een blog maken. Het moet een overzichtspagina worden met artikelen, inspiratie en tutorials die ik gebruik bij mijn leertaken. Mijn idee is om 1 pagina te maken waar je in 2 rijen alle events kan zien. Hij moet responsive zijn en makkelijk aanpasbaar.

De doel van de opdracht is leren hoe je een blog website maakt en jezelf er mee op de hoogte kan houden met de internationale ontwikkelingen (we love web sessies)

Bij deze leertaak ga ik gebruik maken van de framework Sveltekit. Ik heb geen headless CMS nodig voor deze leertaak.

**De reden dat ik voor Sveltekit kies is:**

- Ik wil me verder ontwikkelen in deze framework.
- Grote community, vragen worden snel beantwoord.
- heeft een goede code structuur waar je makkelijk je code kan vinden.
- Goede documentatie.

Ook wil ik een wave in mijn header hebben. Ik heb op internet gekeken en vond deze bron: https://foolishdeveloper.com/css-wave-animation/
Ik ga proberen dit toe te passen aan mijn header.

## Code conventies

- Duidelijke benaming voor de classes
- Duidelijke uitleg bij pushen
- Comments bij code

Ik heb gekeken wat goede kleur combinaties zijn met behulp van deze foto:
<img width="583" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/68944b77-bfd3-4b7f-aa02-d038b93b16f5">

Ik heb uiteindelijk gekozen voor oranje paars omdat ik dit mooie kleuren vind die ook nog eens goed combineren.

# Schetsen


Ik heb een breakdown schets gemaakt van mijn We Love Web overzichtspagina, deze ziet er zo uit:

<img width="491" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/8b02aa13-696f-41dd-bfb8-7115c7303b8f">

Ik heb gekozen voor een 2 column layout en die gaan in rijen onder elkaar door. 

Ik heb nieuwe schetsen gemaakt omdat ik een veel overzichtelijkere view wil op mijn website. Ik wil dat de extra informatie is ingeklapt en pas open gaat wanneer je op de sectie klikt. Zo ziet mijn mobiele wireflow/breakdown schets eruit:

## Wireflow
<img width="490" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/0bf70867-aad2-453c-8ba0-e7e1dba9adbf">

Ook heb ik een desktop schets gemaakt. Voor de desktop schets moet ik ervoor zorgen dat content naar beneden wordt gepushed wanneer ik een sectie aanklik: 

<img width="488" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/6eb34331-e9dd-401d-83d3-3e76bcdb19a4">

Ik heb in figma de schets gemaakt van hoe het er uit moet komen te zien. Wanneer je op read more klikt wordt je gelinkt naar een nieuwe pagina met alleen de content van die bepaalde blog: 
<img width="868" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/818685db-162c-4a99-9f17-c95652ed10ee">


## Figma schets:
Hierbij mijn mobile schets in figma:

<img width="403" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/a9a28ce1-7115-463f-a039-1e3b57aaa2c9">

Hierbij mijn desktop schets in figma:

<img width="659" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/6bfa7185-4ffc-4c3e-b424-7327675d9032">

Dit gebeurt er wanneer je op een blog klikt: 
<img width="823" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/4223e852-2e2d-4298-b22f-d6ade0c4cb9d">


## Nieuwe Figma schetsen

Ik was met mijn idee om content te hiden in een div naar Joost gegaan. Die vertelde me dat het vrij moeilijk was om mijn probleem met css op te lossen. Hij gaf toen aan dat ik beter gewoon een readmore kon maken waarna ik naar een nieuwe pagina ga. Om dit te kunnen realiseren ben ik opnieuw begonnen met schetsen. Voor mij werkt schetsen maken in Figma veel beter dan op papier. Ik heb dan een veel duidelijkere beeld van wat ik wil ga maken.

Ik heb gekozen voor een 3 column layout bij een groot scherm: 
<img width="845" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/6be852ee-216f-4aa5-91e3-d177914f2fb2">


Voor een tablet scherm heb ik gekozen voor een 2 column layout:

<img width="364" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/c0bee84b-4baf-4b61-bd9d-7b9b8e3ceffc">

En voor een telefoon scherm een 1 column layout:

<img width="204" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/1b1219fb-e791-42ac-8757-a80a965d7762">

# Bouwen

Dit is hoe mijn code structuur er uit ziet:

<img width="299" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/451d1174-2547-4bb9-a10b-b157f0dfa017">


Ik heb een +page.server.js bestand aangemaakt. Ik gebruik hygraph om data op te halen ik heb hiervoor een query gemaakt. Die ziet er zo uit:

```js
import { HYGRAPH_URL, HYGRAPH_KEY } from '$env/static/private';

export async function load({}) {
	const query = `
		query Blogs {
			blogs {
				title
				date
				notes {
					html
				}
				image {
					url
				}
			}
		}
	`;
```

Ook heb ik een .env bestand aangemaakt en daar de hygraph key en url in gezet. Op deze manier maak ik connectie met mijn hygraph cms en kan ik content ophalen.

```html
{#each data.blogs as { title, date, image, notes } (title)}
			<section>
				<h1>{title}</h1>
				<date>{date}</date>
				<img src={image.url} alt="" />
				<h2>- Notes -</h2>
				<p>{@html notes.html}</p>
			</section>
		{/each}
```

Hierboven zie je hoe een event op een semantische manier is gestructureerd. Onder "Notes" komt alle informatie die je hebt geleerd of wat er is verteld tijdens het event. Ik haal alles op uit Hygraph en met een for each methode haal ik de titel datum plaatje en notes op voor elk aparte event. Zo hoef ik niet mezelf te herhalen.

Ik gebruik @html omdat ik de text die in mijn Hygraph wil hebben zoals het staat. Als ik dit niet doe krijg ik puur html terug(bijvoorbeeld: een p en li krijg je dan te zien) Dit wordt ook wel escaping genoemd, in de meeste frameworks wordt escaping standaard gebruikt voor veiligheids redenen. Een hacker kan anders namelijk code in je html stoppen. Ik heb deze svelte docs gebruikt om achter te komen wat ik moet doen om dit te laten werken: https://svelte.dev/docs/special-tags


Ik heb nu van mijn blog ook een component gemaakt. Ik geef data mee zodat mijn component hier gebruik van kan maken. Zo laat geef ik hem mee:

```html
<main>
		<Blog {data} />
		
		<section>
			<h1>Event</h1>
			<time datetime="06/03/2023">Date</time>

			<img src="" alt="img" />
			<h2>- Notes -</h2>
		</section>
	</main>
```

Ik importeer mijn component zo:

```js
<script>
	// You can add any script logic here if needed
	export let data;

	import Blog from '$lib/components/blog/blog.svelte';

	console.log(data);
</script>
```

En zo ziet mijn component structuur er uit:

<img width="143" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/324e1566-53b9-4339-a6d4-b3d6841d69ac">

En dit is wat ik in mijn component heb staan:

```html
<script>
	export let data;
	console.log('Ik ben hier:', data);
</script>

{#each data.blogs as { title, date, image, notes } (title)}
	<section>
		<h1>{title}</h1>
		<date>{date}</date>
		<img src={image.url} alt="" />
		<h2>- Notes -</h2>
		<p>{@html notes.html}</p>
	</section>
{/each}
```

Eerst was mijn data undefined omdat ik dus geen data meegaf in de page.server pagina waar ik de component aanroep.

Voor de wave in mijn header heb ik deze link gebruikt: https://foolishdeveloper.com/css-wave-animation/#:~:text=Horizontal%20CSS%20Wave-,Animation,-The%20horizontal%20wave

Zo ziet mijn css er uit voor mijn wave:

```css
.box {
		position: relative;
		width: 50%;
		height: 50%;
	}

	.box:hover:before {
		transform: translate(-50%, -50%) scale(1);
		filter: blur(50px);
	}
	.box-inner {
		position: relative;
		width: 100%;
		height: 100%;
	}
	.box:before,
	.box-inner {
		background-color: var(--color-secondary);
		box-shadow: 2px 2px 12px 0 rgba(0, 0, 0, 0.58);

		background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' width='1600' height='198'%3e%3cdefs%3e%3clinearGradient id='a' x1='50%25' x2='50%25' y1='-10.959%25' y2='100%25'%3e%3cstop stop-color='%23fcc900' stop-opacity='.25' offset='0%25'/%3e%3cstop stop-color='%23fcc900' offset='100%25'/%3e%3c/linearGradient%3e%3c/defs%3e%3cpath fill='url(%23a)' fill-rule='evenodd' d='M.005 121C311 121 409.898-.25 811 0c400 0 500 121 789 121v77H0s.005-48 .005-77z'/%3e%3c/svg%3e"),
			url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' width='1600' height='198'%3e%3cdefs%3e%3clinearGradient id='a' x1='50%25' x2='50%25' y1='-10.959%25' y2='100%25'%3e%3cstop stop-color='%23fcc900' stop-opacity='.25' offset='0%25'/%3e%3cstop stop-color='%23fcc900' offset='100%25'/%3e%3c/linearGradient%3e%3c/defs%3e%3cpath fill='url(%23a)' fill-rule='evenodd' d='M.005 121C311 121 409.898-.25 811 0c400 0 500 121 789 121v77H0s.005-48 .005-77z'/%3e%3c/svg%3e"),
			url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' width='1600' height='198'%3e%3cdefs%3e%3clinearGradient id='a' x1='50%25' x2='50%25' y1='-10.959%25' y2='100%25'%3e%3cstop stop-color='%23fcc900' stop-opacity='.25' offset='0%25'/%3e%3cstop stop-color='%23fcc900' offset='100%25'/%3e%3c/linearGradient%3e%3c/defs%3e%3cpath fill='url(%23a)' fill-rule='evenodd' d='M.005 121C311 121 409.898-.25 811 0c400 0 500 121 789 121v77H0s.005-48 .005-77z'/%3e%3c/svg%3e");
		background-repeat: repeat-x;
		background-size: 1600px 50%;
		background-position:
			0 130%,
			-50px 130%,
			500px 130%;

		animation: 20s waves linear infinite forwards;
	}

	@keyframes waves {
		to {
			background-position:
				1600px 130%,
				3150px 130%,
				5300px 130%;
		}
	}
```

Ik gebruik in plaats van een slug een id om een nieuwe url te bieden voor mijn "read more" pagina. Zo ziet mijn nieuwe map structuur eruit: 

<img width="164" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/42cdb0a7-a758-4dfc-aab7-181d92d8642a">

Ik moest hiervoor weer mijn Hygraph key en url importeren en de gql:

<img width="522" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/4a2067fc-39be-49e7-93b5-711d2a88610b">

Ook heb ik een nieuwe query gemaakt in Hygraph waar ik de id meegeef en ik een where aan toevoeg zodat hij specifiek 1 id meegeeft voor mijn url.

Voor de Read morge page heb ik een header component geimporteerd en heb ik weer een for each query gemaakt om te zorgen dat de data geladen wordt. De data dat ik namelijk terug krijg zit in een array. Wat ik ook mogelijk heb kunnen doen is: data.blogs[0].title (voorbeeld) 
omdat er maar 1 specifieke data geladen wordt in de array kan je het ook op deze manier dus doen. Ik zelf heb er echter voor gekozen om het in een for each te doen: 

```html
<body>
	<Header />

	<main>
		{#if data.blogs}
			{#each data.blogs as { notes, title, date, image } (title)}
				<section class="blog">
					<h2>{title}</h2>
					<date>{date}</date>
					<div class="imageNotes">
						<img src={image.url} alt="event plaatje" loading="lazy" />
						<div>
							<h2 class="notesHeader">-Notes-</h2>
							<p class="notes">{@html notes.text}</p>
						</div>
					</div>
				</section>
			{/each}
		{:else}
			<p>Post not found.</p>
		{/if}
	</main>
</body>
```

# Integreren

Ik heb de website live weten te kunnen zetten op Vercel. Hierbij de link: https://i-love-web-app-one.vercel.app/

<img width="1027" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/40b62319-ead9-49d9-b35c-c6cc50e8140c">


# Testen

## Lighthouse test

**Performance**
Ik heb een performance test uitgevoerd op mijn webpagina. De score viel erg tegen:

<img width="738" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/eb038011-497e-4e3b-8f05-02a7ea7b0300">

Het grootste probleem was de Largest Contentful Paint element. Dit komt omdat mijn plaatje die ik uit Hygraph ophaal best groot is.

<img width="671" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/a6386094-15f6-4156-8aae-9bec81d3ca84">

Voor de rest heb ik javascript in mijn code staan dat nog niet gebruikt wordt. Ik probeerde view transitions toe te passen maar dat is helaas nog niet gelukt.


**Accesibility**
Ook heb ik een accessibility test uitgevoerd op mijn website. Hier kwam een goede score uit!

<img width="527" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/3fd4c65f-4f19-4f63-84a1-bf9abf0d79be">

Ik heb als opmerking dat ik geen title heb toegevoegd aan mijn website. Dit is nu wel het geval.

<img width="764" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/8c940490-5433-49cd-8910-8db03dfdf3b2">


## Browser test

Ik heb op verschillende browsers mijn website getest.

**Chrome:**

In Chrome werkt de website prima!
<img width="1189" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/abfa21f0-a829-4882-9b36-a0e52253127b">

**Safari:**

In safari blijkt dat de golvende animaties in de header niet helemaal lekker lopen. 

<img width="1440" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/bf4964db-423e-4a54-abfc-847da444f1b4">


## Device test:

**Samsung internet browser(phone):**

Ik heb voor de Samsung internet browser getest op dark mode. Zoals je ziet is de achtergrond zwart wat de website gelijk een stuk lelijker maakt. Wel is alles wel nog te lezen alleen zijn de contrasten wat donkerder: 

<img width="245" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/db37374a-5192-4ac8-9200-ec9bf00d5d2f">


**Chrome browser(phone):**

Als je de Chrome browser opent op je telefoon dan ziet het er wel netjes uit:

<img width="243" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/11baea68-935b-441f-8f9b-293cc8f98657">


## Colour contrast analyser

Ik heb ook gekeken naar mijn kleuren contrast en dat zag er prima uit op 1 gedeelte na. Namelijk het versterkt contrast met normale tekst. Verder heb ik een contrastverhouding gekregen van 6,2:1. Ik heb de kleuren voor nu gelaten omdat ik het er zo goed en duidelijk genoeg uit zie vinden.

<img width="473" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/4148eb36-4b17-4959-b8a8-2078f0d91ba0">


## Html validator

Ik heb hem door de html validator laten lopen maar krijg veel errors waar ik niks aan heb. Zoals je ziet zijn er veel errors over het niet goed sluiten van tags terwijl die wel goed gesloten zijn:

<img width="1017" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/148605c5-7ea0-47f0-95fe-4b9e53b8a977">


## Pagespeed insight

Ook heb ik een pagespeed insight test gedaan waar ik op bijna alle vlakken een goed score uit kreeg. Ik scoor op SEO 85 dit komt omdat mijn document geen metabeschrijving heeft: 

<img width="1295" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/03f85287-59bc-4d68-9154-e17b428e8e46">

## Tab Test

Ik Heb een tab test gedaan en gekeken of je door de website kan tabben en dit ging vrij goed. Het enige probleem wat ik zag is dat de outlining soms over de plaatje erboven heen gaat waardoor het een beetje lelijk is maar verder is het goed navolgbaar.

<img width="332" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/9a4297bf-5281-417f-8050-28b3d0994750">



