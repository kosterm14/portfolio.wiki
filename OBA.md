- [Opdrachtgever](https://github.com/kosterm14/portfolio/wiki/OBA#opdrachtgever)
- [Designs](https://github.com/kosterm14/portfolio/wiki/OBA#designs)
- [View transitions API](https://github.com/kosterm14/portfolio/wiki/OBA#view-transitions-api)
- [Performance](https://github.com/kosterm14/portfolio/wiki/OBA#performance)
- [Responsive](https://github.com/kosterm14/portfolio/wiki/OBA#responsive)

## Opdrachtgever

## Designs

## View transitions API
Ik ging donderdag 16 mei naar [fronteers](https://www.meetup.com/fronteers-nl/events/300155112/) op de FDND locatie. Hier kwam een gastspreker (Jad Joubran) praten over de view transition API en wat je hier mee kunt doen. Dit heeft me geinspireerd om de API zelf ook te gebruiken. 

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/3167c8b9-3627-4986-beba-4e071d5d34ed" width= 50%>

Ik heb Krijn verteld dat ik de API wou gebruiken en hij stuurde me [deze](https://daverupert.com/2023/05/getting-started-view-transitions/) getting started with view transitions guide die ik heb doorgelezen. Ook stuurde hij me [deze](https://developer.chrome.com/blog/view-transitions-update-io24?hl=nl) view transition update logs en vertelde hij me het verschil tussen single page en multi page view transitions.

Ik heb de [MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API) een beetje doorgelezen maar ik heb voornamelijk met behulp van de [svelte docs](https://svelte.dev/blog/view-transitions) view transitions werkend gekregen in svelte. Ik heb dit gedaan door de volgende code in mijn +layout.svelte te zetten. 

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

## Performance

## Responsive