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

<div class="lines"></div>
<div class="glass"></div>

<style>
	.lines {
        position: absolute;
        inset: 0;
        pointer-events: none;
        background:
            repeating-linear-gradient(to bottom, rgb(0 0 0 / 0.15) 0 4px, transparent 4px 10px);
        animation: roll 1s linear infinite;
    }

	.glass {
        position: absolute;
        inset: 0;
        background: radial-gradient(ellipse at center, transparent 55%, rgb(0 0 0 / 0.5));
        pointer-events: none;
    }


	@keyframes roll {
        to {
            background-position: 0 10px;
        }
    }
	
</style>