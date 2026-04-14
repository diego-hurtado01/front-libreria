<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>


<svelte:head><link rel="icon" href={favicon} /></svelte:head>
<ul>
	<li>
		<a href="/">inicio</a>
	</li>
	<li>
		<a href="/authors">autores</a>
	</li>
	<li>
		<a href="/movies">peliculas</a>
	</li>
	<li>
		<a href="/categories">categorias</a>
	</li>
	 <li>
		<a href="/books">Libros</a>
	</li> 
</ul>
<div style="background-color: ">
	{@render children()}
</div>
