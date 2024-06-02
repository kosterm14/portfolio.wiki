- [Opdrachtgever](https://github.com/kosterm14/portfolio/wiki/OBA#opdrachtgever)
- [Designs](https://github.com/kosterm14/portfolio/wiki/OBA#designs)
- [View transitions API](https://github.com/kosterm14/portfolio/wiki/OBA#view-transitions-api)
- [Progressive enhancements](https://github.com/kosterm14/portfolio/wiki/OBA#progressive-enhancements)
- [Lighthouse](https://github.com/kosterm14/portfolio/wiki/OBA#lighthouse)
- [Performance](https://github.com/kosterm14/portfolio/wiki/OBA#performance)
- [Responsive](https://github.com/kosterm14/portfolio/wiki/OBA#responsive)
- [Atomic design](https://github.com/kosterm14/portfolio/wiki/OBA#atomic-design)
- [Knelpunten](https://github.com/kosterm14/portfolio/wiki/OBA#knelpunten)
- [Mogelijke oplossingen](https://github.com/kosterm14/portfolio/wiki/OBA#mogelijke-oplossingen)

## Opdrachtgever
Ik heb bijna wekelijks meetings gehad met mijn OBA opdrachtgever Mark Vos. Dit deden we zowel fysiek als online. In deze meetings bespraken we de voortgang, stelde ik vragen, liet ik mijn code en designs zien en meer.

### 24/04
Vandaag heb ik de eerste meeting met mijn nieuwe opdrachtgever. Ik kom net van CMD dus ik begin nu voor het eerst aan deze opdracht en ga vandaag mijn opdrachtgever voor het eerst spreken.

Ik heb gewerkt aan een error pagina voor de OBA website, deze pagina is te zien als je een onbekend pad invult en laat de gebruiker zo weten dat er een fout is. 

Mark snapte in eerste instantie niet precies hoe je op deze pagina kwam. Hij dacht in eerste instantie dat dit een algemene error pagina was die alle errors afhandelde. Hij was hierna verward tussen server errors en gebruiker errors. Ik heb het hem nogmaals uitgelegd en heb het voor hem verduidelijkt. Het is een pagina die alle errors afhandeld van verkeerd ingevulde paden. Dit handeld gebruikers fouten af in het invullen van een pad en niet server fouten. Na mijn verduidelijking snapte hij het wel.

Ik vroeg Mark hoe hij precies wou dat deze pagina eruit ging zien en hij gaf aan wat hij de belangrijkste punten vond:
- Een gebruiker moet terug kunnen naar de voorgaande pagina
- De gebruiker moet feedback krijgen dat het niet aan hem ligt maar aan het systeem
- Een duidelijke route terug naar de home pagina
- Een chatomgeving om gebruikers te helpen
- Het moet vriendelijk zijn

Mark vond het erg fijn dat ik meedacht aan nieuwe functionaliteit voor de OBA website en gaf aan dat OBA een doelgroep heeft die niet super digivaardig is dus een manier om fouten af te handelen komt goed van pas.

### 08/05

### 22/05

### 29/05

### 05/06

## Designs

## View transitions API
Ik ging donderdag 16 mei naar [fronteers](https://www.meetup.com/fronteers-nl/events/300155112/) op de FDND locatie. Hier kwam een gastspreker (Jad Joubran) praten over de view transition API en wat je hier mee kunt doen. Dit heeft me geinspireerd om de API zelf ook te gebruiken. 

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/3167c8b9-3627-4986-beba-4e071d5d34ed" width= 50%>

Ik heb Krijn verteld dat ik de API wou gebruiken en hij stuurde me [deze](https://daverupert.com/2023/05/getting-started-view-transitions/) getting started with view transitions guide die ik heb doorgelezen. Ook stuurde hij me [deze](https://developer.chrome.com/blog/view-transitions-update-io24?hl=nl) view transition update logs en vertelde hij me het verschil tussen single page en multi page view transitions.

Ik heb de [MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API) een beetje doorgelezen maar ik heb voornamelijk met behulp van de [Svelte docs](https://svelte.dev/blog/view-transitions) view transitions werkend gekregen in svelte. Ik heb dit gedaan door de volgende code in mijn +layout.svelte te zetten. 

Deze code zorgt ervoor dat als view transitions niet gesupport worden door de browser dat de functie niet uitgevoerd wordt. Als view transitions wel gesupport worden door de browser zal het bij elke navigatie de view transition starten.


```svelte
<script>
    import { onNavigate } from '$app/navigation';

    onNavigate((navigation) => {
        if (!document.startViewTransition) return;

        return new Promise((resolve) => {
            document.startViewTransition(async () => {
	        resolve();
	        await navigation.complete;
	    });
	});
    });
</script>
```

Ik heb de standaard view transition animatie vervangen door mijn eigen omdat ik het wat opvallender wou maken dan een standaard fade. De transition nu is een fade out van de oude pagina die naar links slide terwijl de nieuwe pagina in fade en vanaf rechts in slide.

![viewtrans](https://github.com/kosterm14/portfolio/assets/61830362/8ed5fe2a-c2c9-464c-ad8b-eeb0bde45318)

```css
        @keyframes fade-in {
		from {
			opacity: 0;
		}
	}

	@keyframes fade-out {
		to {
			opacity: 0;
		}
	}

	@keyframes slide-from-right {
		from {
			transform: translateX(30px);
		}
	}

	@keyframes slide-to-left {
		to {
			transform: translateX(-30px);
		}
	}

	:root::view-transition-old(root) {
		animation:
			180ms cubic-bezier(0.4, 0, 1, 1) both fade-out,
			600ms cubic-bezier(0.4, 0, 0.2, 1) both slide-to-left;
	}

	:root::view-transition-new(root) {
		animation:
			420ms cubic-bezier(0, 0, 0.2, 1) 90ms both fade-in,
			600ms cubic-bezier(0.4, 0, 0.2, 1) both slide-from-right;
	}
```

### Progressive enhancements
Ik kreeg van Ivar de tip dat ik het toegankelijker kon maken door animaties uit te schakelen in mijn css indien de gebruiker prefers reduced motion heeft ingeschakeld. Ik had hier voorheen al gebruik van gemaakt en heb het hierom ook hier toegevoegd.

```css
@media (prefers-reduced-motion) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

## Lighthouse

## Performance

## Responsive

## Atomic design
Voor dit project maken we gebruik van [atomic design](https://medium.com/deliveryherotechhub/atomic-design-system-in-frontend-bdbb919290b4). Svelte heeft een goede manier ingebouwd om dit te doen.

> Any other files inside a route directory are ignored by SvelteKit. This means you can colocate components and utility modules with the routes that need them. If components and modules are needed by multiple routes, it's a good idea to put them in [$lib](https://kit.svelte.dev/docs/modules#$lib). ([Source](https://kit.svelte.dev/docs/routing#other-files))

Ik heb alle componenten ingedeeld in atoms, molecules en organisms. Hier heb ik mapjes voor gemaakt in de $lib.

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/5810b355-9fc4-41ec-97a9-32b5f3b0061c" width= 20%>

In mijn `$lib/index.js` heb ik vervolgens alles geexporteerd.

```js
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
export { default as LinkButton } from './atoms/linkButton.svelte';
export { default as Button } from './atoms/button.svelte';
export { default as Toggle } from './atoms/toggle.svelte';

// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
export { default as Header } from './molecules/header.svelte';
export { default as Card } from './molecules/card.svelte';
export { default as ReservationCard } from './molecules/reservationCard.svelte';
export { default as Table } from './molecules/table.svelte';
export { default as Nav } from './molecules/nav.svelte';
export { default as Footer } from './molecules/footer.svelte';
export { default as HeroLogo } from './molecules/heroLogo.svelte';
export { default as BreadCrumbs } from './molecules/breadCrumbs.svelte';
export { default as Chatbot } from './molecules/chatbot.svelte';

// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
export { default as SmallCarrousel } from './organisms/smallCarrousel.svelte';
``` 

Als ik deze componenten dan op wil halen (zoals bijvoorbeeld in de home page hieronder) dan importeer ik ze op die pagina op deze manier.

```svelte
<script>
    import { Card, Header, BreadCrumbs, Chatbot } from '$lib/index.js';
</script>
```

Na het importeren kun je ze zo oproepen

```svelte
<Card/>
<Header/>
<BreadCrumbs/>
<Chatbot/>
```

## Knelpunten
> tijdens het maken van deze website
- Nieuwe opdracht:
- Code conventies:
- Projectboard:

### Knelpunten
> voor als ik ooit nog verder zou gaan met deze website
- 1
- 2
- 3

## Mogelijke oplossingen
> tijdens het maken van deze website
- 1
- 2
- 3

### Mogelijke oplossingen
> voor als ik ooit nog verder zou gaan met deze website
- 1
- 2
- 3