## Data ophalen in VS Code
Met onderstaande code fetch ik alle public repos van mijn GitHub account kosterm14 doormiddel van de GitHub api url. Deze apiUrl is dezelfde url als degene die ik aan het testen was in Postman in mijn vooronderzoek in de analyse fase. Als iemand deze code zou willen gebruiken zouden ze alleen mijn GitHub naam moeten vervangen met hun eigen.

```svelte
    <script>
	import { onMount } from 'svelte';

	onMount(() => {
		const username = 'kosterm14';
		const apiUrl = `https://api.github.com/users/${username}/repos`;

		fetch(apiUrl)
			.then((response) => response.json())
			.then((repos) => {
				console.log(repos);
			});
	});
    </script>
```

Ik console.log de repos en krijg ze zo allemaal te zien.
 
<img src= "https://github.com/kosterm14/portfolio/assets/61830362/f6053489-4389-4b0e-9eaf-000f7f169b64" width= 70%>

Ik haal hierna alle repo.url's, repo.names en repo.descriptions op uit de array en zet ik deze in een unordered list.

Dit is wat je nu te zien krijgt op de website:

<img src= "https://github.com/kosterm14/portfolio/assets/61830362/2c3512ba-ebd6-433e-8f18-95dff69944a7" width= 70%>

Het probleem is dat dit gewoon een lijst is met links die naar de GitHub pagina van de repo's verwijzen. Ik wil de repo's embedded op de website hebben. Ook heb ik 42 repo's op mijn GitHub maar dit laat er maar 30 zien. Ik ben er, [na wat googlen](https://github.com/orgs/community/discussions/24396), achter gekomen dat de GitHub API automatisch pagination voor je doet en er expres maar 30 laat zien tenzij anders aangegeven. Ik heb de apiUrl query aangepast om er 50 te tonen door ?per_page=50 toe te voegen.

# De website
## Landingspage
Ik heb een [tutorial](https://www.youtube.com/watch?v=AaO-LmExmkM&ab_channel=Codegrid) gebruikt van het YouTube kanaal Codegrid. Deze tutorial was doorgestuurd door mijn klasgenoot Trisjan en zo vond ik ook dit kanaal. Ik heb doormiddel van deze tutorial en GSAP Scrolltrigger een animatie gemaakt waarmee je seamlessly kunt transitionen tussen tekst en een image.

![porfolio landingspage animation](https://github.com/kosterm14/portfolio/assets/61830362/729a959c-7f7e-4c1b-8274-70adbbdbb4d5)

Je doet dit door

## Horizontal carousel

## Footer