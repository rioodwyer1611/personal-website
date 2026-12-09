<script lang="ts">
	import Crash from '#lib/components/Crash.svelte'
	import Terminal from '#lib/components/Terminal.svelte';

	type Stage = 'crash' | 'key' | 'terminal';
	let stage: Stage = $state('crash');
</script>

{#if stage === 'crash'}
	<Crash ondone={() => (stage = 'terminal')} />
{:else if stage === 'key'}
	<button onclick={() => (stage = 'terminal')}>key pressed</button>
{:else}
	<Terminal />
{/if}
