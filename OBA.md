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

## Knelpunten
> tijdens het maken van deze website
- 1
- 2
- 3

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