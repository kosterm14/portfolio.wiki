## Data ophalen in VS Code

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
				const reposList = document.getElementById('repos-list');
				repos.forEach((repo) => {
					const listItem = document.createElement('li');
					listItem.innerHTML = `<a href="${repo.html_url}" target="_blank">${repo.name}</a> - ${repo.description}`;
					reposList.appendChild(listItem);
				});
			})
			.catch((error) => console.error('Error fetching repos:', error));
	});
</script>

<main>
	<h1>My GitHub Repositories</h1>
	<ul id="repos-list"></ul>
</main>
```

![image](https://github.com/kosterm14/portfolio/assets/61830362/2c3512ba-ebd6-433e-8f18-95dff69944a7)
