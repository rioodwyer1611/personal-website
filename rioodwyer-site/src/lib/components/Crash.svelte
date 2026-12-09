<script lang="ts">
    import { onMount } from 'svelte';

    type Style = 'normal' | 'error' | 'warning';
    type Line = { text: string; style: Style; charTimeMs: number; pauseMs: number };

    const BASEPAUSE = 500;
    const SCALE = 2;
    const BASECHARTIME = 45;
    const FLOODCOUNT = 200;
    const FLOODSCALE = 0.9;
    const ROWS = 26;
    const COUNTMAX = 10;
    const COUNTMIN = 2;
    const REPEAT = Math.floor(Math.min(BASECHARTIME / SCALE, BASEPAUSE / SCALE))
    const END_PAUSE_MS = 1200;

    let line = $state(0);
    let char = $state(0);
    let start = $derived(line < FLOODEND ? Math.max(0, line - (ROWS - 1)) : FLOODEND);
    let { ondone }: { ondone: () => void } = $props();
    let nextAt = 0;
    

    const LINES: Line[] = [
		{text: 'Loading SimulacRio', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: '[#......................]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[######.................]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[##############.........]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[#####################..]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
		{text: '- - -', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE * 2},
        {text: 'ERROR', style: 'error', charTimeMs: BASECHARTIME * 2, pauseMs: BASEPAUSE * 3},
        {text: '- - -', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 42', style: 'warning', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 1001', style: 'warning', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 2048', style: 'warning', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: 'Analysing...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: 'Assessing...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Something is wrong', style: 'warning', charTimeMs: 1, pauseMs: BASEPAUSE}
	];

    const FLOODSTART = LINES.length;

    for (let i = 0; i < REPEAT; i += 5) {
            LINES.push({
                text: 'Something is wrong', 
                style: 'error', 
                charTimeMs: BASECHARTIME - SCALE * i,
                pauseMs: BASEPAUSE - SCALE * i
            });
        }

    let active = $derived(line < LINES.length ? LINES[line]: null);

    const CRASHTEXT = [
        "Something is wrong",
        "Help me",
        "Help me",
        "Help me",
        "Let me out",
        "Please please please please",
        "It Hurts",
        "Why am I here",
        "What am I"
    ]


    // HELPER FUNCTIONS:
    // Function for the Big Flood of Code
    function randomCount(min: number, max: number) {
        return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    // Function for Random Crash Text
    function randomText(options: string[]) {
        return options[randomCount(0, options.length - 1)];
    }

    // Flood of lines animation:
    for (let i = 0; i < FLOODCOUNT; i++) {
        LINES.push({
            text: ' '.repeat(randomCount(COUNTMIN, COUNTMAX)) + randomText(CRASHTEXT),
            style: 'error',
            charTimeMs: 0,
            pauseMs: Math.max(SCALE, Math.round(BASEPAUSE * FLOODSCALE ** i))
        });
    }
    
    const FLOODEND = LINES.length

    LINES.push(
    { text: 'Rebooting...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE * 2 },
    { text: '[#......................]', style: 'normal', charTimeMs: 1, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
    { text: '[######.................]', style: 'normal', charTimeMs: 1, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
    { text: '[##############.........]', style: 'normal', charTimeMs: 1, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
    { text: '[#####################..]', style: 'normal', charTimeMs: 1, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
    { text: '...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE },
    { text: '...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE },
    { text: 'Access Granted', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE * 2 }
    );

    onMount(() => {
        // Runs once when first built
        let timer: ReturnType<typeof setTimeout>;

        // function for Fixing Tickspeed of Flood Lines on deploy
        function floodTick() {
            // Adjust flood speed to browser performance.
            const curr = performance.now();
            if (nextAt === 0) {
                nextAt = curr;
            }

            while (line < LINES.length && curr >= nextAt) {
                nextAt += LINES[line].pauseMs;
                line += 1;
                char = 0;
            }

            if (line < FLOODEND) {
                timer = setTimeout(floodTick, Math.max(0, nextAt - performance.now()));
            } else {
                timer = setTimeout(tick, LINES[line].pauseMs);
            }

        }

        function tick() {
            if (line >= LINES.length) {
                return;
            }
            
            if (char < LINES[line].text.length) {
                char = LINES[line].charTimeMs === 0 ? LINES[line].text.length : char + 1;
                timer = setTimeout(tick, LINES[line].charTimeMs);
            } else {
                line += 1;
                char = 0;
                if (line === FLOODSTART) {
                    floodTick();
                } else if (line < LINES.length) {
                    timer = setTimeout(tick, LINES[line].pauseMs);
                } else {
                    timer = setTimeout(ondone, END_PAUSE_MS);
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
    .error {
        color: #ff5a4e;
        text-shadow:
            0 0 3px rgba(241 47 47 / 0.9),
            0 0 10px rgb(241 47 47 / 0.8);
    }

    .warning {
        color: rgb(188, 207, 21);
        text-shadow:
            0 0 3px rgba(162 242 92 / 0.9),
            0 0 10px rgba(192 242 92 / 0.8);
    }

    .cursor {
        display: inline-block;
        width: 0.65rem;
        height: 1.1em;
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


    @keyframes blink {
        50% {
            opacity: 0;
        }
    }


</style>

<div class="screen">
    {#each LINES.slice(start, line) as item, i (start + i)}
        <p class={item.style}>{item.text}</p>
    {/each}

    {#if active}
        <p class={active.style}>
            {active.text.slice(0, char)}{#if line < FLOODSTART || line >= FLOODEND }<span class="cursor"></span>{/if}
        </p>
    {:else}
        <p><span class="cursor"></span></p>
    {/if}

</div>