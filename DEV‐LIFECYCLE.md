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

```html
<section>
			<h1>Event</h1>
			<time datetime="06/03/2023">Date</time>

			<img src="" alt="img" />
			<h2>- Notes -</h2>

			<textarea name="" id="" cols="30" rows="10">Typ hier je aantekeningen!</textarea>
		</section>
```

Hierboven zie je hoe een event is gestructureerd. Onder "Notes" komt alle informatie die je hebt geleerd of wat er is verteld tijdens het event. En in de textarea kan je je aantekeningen typen tijdens het event zelf.

# Integreren

# Testen