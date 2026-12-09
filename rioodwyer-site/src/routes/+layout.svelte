<script lang="ts">
	import './layout.css';
	import favicon from '#lib/assets/Favicon.png';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
<title>SimulacRio</title>
	<link type="image/png" href={favicon} />
</svelte:head>

{@render children()}
