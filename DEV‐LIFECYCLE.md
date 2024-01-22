Welcome to the i-love-web-app wiki!

# Analyseren

Voor deze opdracht wil ik een blog maken. Het moet een overzichtspagina worden met artikelen, inspiratie en tutorials die ik gebruik bij mijn leertaken. Mijn idee is om 1 pagina te maken waar je in 2 rijen alle events kan zien. Hij moet responsive zijn en makkelijk aanpasbaar.

De doel van de opdracht is leren hoe je een blog website maakt en jezelf er mee op de hoogte kan houden met de internationale ontwikkelingen (we love web sessies)

Bij deze leertaak ga ik gebruik maken van de framework Sveltekit. Ik heb geen headless CMS nodig voor deze leertaak.

**De reden dat ik voor Sveltekit kies is:**

- Ik wil me verder ontwikkelen in deze framework.
- Grote community, vragen worden snel beantwoord.
- heeft een goede code structuur waar je makkelijk je code kan vinden.
- Goede documentatie.

# Schetsen

Ik heb een breakdown schets gemaakt van mijn We Love Web overzichtspagina, deze ziet er zo uit:

<img width="491" alt="image" src="https://github.com/modous/i-love-web-app/assets/34092733/8b02aa13-696f-41dd-bfb8-7115c7303b8f">

Ik heb gekozen voor een 2 column layout en die gaan in rijen onder elkaar door.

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



# Integreren

# Testen