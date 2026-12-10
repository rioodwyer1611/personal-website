<script lang="ts">
    import { onMount } from 'svelte';

    type Style = 'normal' | 'error';
    type Line = { text: string; style: Style; charTimeMs: number; pauseMs: number };

    const BASEPAUSE = 300;
    const SCALE = 2;
    const BASECHARTIME = 35;
    const FLOODCOUNT = 200;
    const FLOODSCALE = 0.9;
    const FLOOD_BEEP_EVERY = 3;
    const ROWS = 26;
    const COUNTMAX = 10;
    const COUNTMIN = 2;
    const REPEAT = Math.floor(Math.min(BASECHARTIME / SCALE, BASEPAUSE / SCALE))
    const END_PAUSE_MS = 1200;
    const LINES_PER_FRAME = 2;

    let line = $state(0);
    let char = $state(0);
    let start = $derived(line < FLOODEND ? Math.max(0, line - (ROWS - 1)) : FLOODEND);
    let { ondone, context }: { ondone: () => void; context: AudioContext } = $props();
    

    const LINES: Line[] = [
		{text: 'Loading SimulacRio', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: '[#......................]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[######.................]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[##############.........]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
        {text: '[#####################..]', style: 'normal', charTimeMs: 10, pauseMs: Math.max(BASEPAUSE, Math.floor(Math.random() * BASEPAUSE * SCALE))},
		{text: '- - -', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: 'ERROR', style: 'error', charTimeMs: BASECHARTIME * 2, pauseMs: BASEPAUSE},
        {text: '- - -', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 42', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 1001', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Error at line 2048', style: 'error', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: 'Analysing...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
        {text: 'Assessing...', style: 'normal', charTimeMs: BASECHARTIME, pauseMs: BASEPAUSE},
		{text: 'Something is wrong', style: 'error', charTimeMs: 1, pauseMs: BASEPAUSE}
	];

    const FLOODSTART = LINES.length;

    for (let i = 0; i < REPEAT; i += 5) {
            LINES.push({
                text: 'Something is wrong', 
                style: 'error', 
                charTimeMs: BASECHARTIME - SCALE * i/3,
                pauseMs: BASEPAUSE - SCALE * i/12
            });
        }

    let active = $derived(line < LINES.length ? LINES[line]: null);

    const CRASHTEXT = [
        "Something is wrong",
        "Help me",
        "Let me out",
        "Please please please please",
        "It Hurts",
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
        let timer: ReturnType<typeof setTimeout>;
        let good: AudioBuffer;
        let bad: AudioBuffer;

        async function load(url: string) {
            const data = await fetch(url).then((response) => response.arrayBuffer());
            return context.decodeAudioData(data);
        }

        function beep(buffer: AudioBuffer) {
            const source = context.createBufferSource();
            const gain = context.createGain();

            source.buffer = buffer;
            gain.gain.value = 0.25;
            source.connect(gain).connect(context.destination);
            source.start();
            return source;
        }

        // function for Fixing Tickspeed of Flood Lines on deploy
        function floodTick() {
            let flood: AudioBufferSourceNode | undefined;
            let frame = 0;

            // Adjust flood speed to browser performance.
            line = Math.min(line + LINES_PER_FRAME, FLOODEND);
            char = 0;
            if (frame++ % FLOOD_BEEP_EVERY === 0) {
                flood?.stop();
                flood = beep(bad);
            }
            if (line < FLOODEND) {
                requestAnimationFrame(floodTick);
            } else {
                timer = setTimeout(tick, LINES[line].pauseMs)
            }

        }

        function tick() {
            if (line >= LINES.length) {
                return;
            }
            
            if (char < LINES[line].text.length) {
                if (LINES[line].charTimeMs > 0) {
                    beep(LINES[line].style === 'error' ? bad : good);
                }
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

        void (async () => {
            [good, bad] = await Promise.all([
                load('/audio/crash_sounds/beep.mp3'),
                load('/audio/crash_sounds/beep_bad.mp3')
            ]);
            timer = setTimeout(tick, LINES[0].pauseMs);
        })();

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