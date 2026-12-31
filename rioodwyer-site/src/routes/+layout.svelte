<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/Favicon.png';
	import '@fontsource/tiny5'

	let { children } = $props();
</script>

<svelte:head>
<title>Rio O'Dwyer - Data Scientist</title>
	<link type="image/png" href={favicon} />
</svelte:head>

{@render children()}
