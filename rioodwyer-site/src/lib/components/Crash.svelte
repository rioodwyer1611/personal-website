<script lang="ts">
    import { onMount } from 'svelte';

    type Style = 'normal' | 'error';
    type Line = { text: string; style: Style; charTimeMs: number; pauseMs: number };

    const LINES: Line[] = [
		{text: 'Loading SimulacRio', style: 'normal', charTimeMs: 45, pauseMs: 500},
        {text: '[#......................]', style: 'normal', charTimeMs: 5, pauseMs: 300},
        {text: '[######.................]', style: 'normal', charTimeMs: 0, pauseMs: 450},
        {text: '[##############.........]', style: 'normal', charTimeMs: 0, pauseMs: 100},
        {text: '[#####################..]', style: 'normal', charTimeMs: 0, pauseMs: 300},
		{text: 'Error has occurred', style: 'error', charTimeMs: 45, pauseMs: 500},
		{text: 'Error at line 42', style: 'normal', charTimeMs: 45, pauseMs: 500},
		{text: 'Error at line 1001', style: 'normal', charTimeMs: 45, pauseMs: 500},
		{text: 'Error at line 2048', style: 'normal', charTimeMs: 45, pauseMs: 500},
		{text: 'Something is wrong', style: 'normal', charTimeMs: 45, pauseMs: 500}
	];

    let line = $state(0);
    let char = $state(0);

    let active = $derived(line < LINES.length ? LINES[line]: null);

    onMount(() => {
        // Runs once when first built
        let timer: ReturnType<typeof setTimeout>;

        function tick() {
            if (line >= LINES.length) {
                return;
            }
            
            if (char < LINES[line].text.length) {
                char += 1;
                timer = setTimeout(tick, LINES[line].charTimeMs);
            } else {
                line += 1;
                char = 0;
                if (line < LINES.length) {
                    timer = setTimeout(tick, LINES[line].pauseMs);
                }
            }

        }

        timer = setTimeout(tick, LINES[0].pauseMs);
        return () => {
            clearTimeout(timer);
        };
    });
</script>

<style>
    .lines {
        position: absolute;
        inset: 0;
        pointer-events: none;
        background:
            repeating-linear-gradient(to bottom, rgb(0 0 0 / 0.15) 0 4px, transparent 4px 10px);
    }

    .error {
        color: #ff5a4e;
        text-shadow:
            0 0 3px rgba(241 47 47 / 0.9),
            0 0 10px rgb(241 47 47 / 0.8);
    }

    .cursor {
        display: inline-block;
        width: 0.65rem;
        height: 1em;
        vertical-align: text-bottom;
        background: currentColor;
        animation: blink 1s steps(1) infinite;
    }


    .screen {
        position: fixed;
        inset: 0;
        padding: 2.5rem 3rem;
        background: #0b100d;
        color: #5cf2b0;
        font:
            20px/1.45 ui-monospace,
            'SF Mono',
            Menlo,
            monospace;

        text-transform: uppercase;
        letter-spacing: 0.06em;
        text-shadow:
            0 0 3px rgb(92 242 176 / 0.9),
            0 0 10px rgb(92 242 176 / 0.8);
    }

    p {
        white-space: pre;
        margin: 0;
    }

    .glass {
        position: absolute;
        inset: 0;
        background: radial-gradient(ellipse at center, transparent 55%, rgb(0 0 0 / 0.5));
        pointer-events: none;
    }

    @keyframes blink {
        50% {
            opacity: 0;
        }
    }


</style>

<div class="screen">
    {#each LINES.slice(0, line) as item, i (i)}
        <p class={item.style}>{item.text}</p>
    {/each}

    {#if active}
        <p class={active.style}>{active.text.slice(0, char)}<span class="cursor"></span></p>
    {:else}
        <span class="cursor"></span>
    {/if}

    <div class="lines"></div>
    <div class="glass"></div>
</div>