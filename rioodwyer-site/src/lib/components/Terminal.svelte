<script lang="ts">
    import { onMount } from 'svelte';

    const TRACKS = [
        '/audio/one.mp3',
        '/audio/two.mp3',
        '/audio/three.mp3',
        '/audio/four.mp3',
        '/audio/five.mp3',
        '/audio/six.mp3',
    ]

    function pick(except?: string) {
		const pool = except ? TRACKS.filter((track) => track !== except) : TRACKS;
		return pool[Math.floor(Math.random() * pool.length)];
	}

    onMount(() => {
        let current = pick();
        const audio = new Audio(current);
        
        const ctx = new AudioContext();
        const source = ctx.createMediaElementSource(audio);

        const low = ctx.createBiquadFilter();
        low.type = 'lowpass';
        low.frequency.value = 1600;

		const gain = ctx.createGain();
		gain.gain.value = 0.45;
		source.connect(low).connect(gain).connect(ctx.destination);
		
        const advance = () => {
			current = pick(current);
			audio.src = current;
			void audio.play();
		};

		audio.addEventListener('ended', advance);

		const start = () => {
			void ctx.resume().then(() => audio.play());
            if (ctx.state === 'running') {
                window.removeEventListener('pointerdown', start, true);
                window.removeEventListener('keydown', start, true);
            }
		};

        window.addEventListener('pointerdown', start, true);
        window.addEventListener('keydown', start, true);

        void audio.play().then(() => ctx.resume()).then(() => {
            if (ctx.state === 'running') {
                window.removeEventListener('pointerdown', start, true);
                window.removeEventListener('keydown', start, true);
            }}).catch(() => {});
	});
</script>

<style>
    .crt {
        position: fixed;
        inset: 0;
        background: #020806;
        color: #8cff9a;
        font:
            16px/1.5 ui-monospace,
            'SF Mono',
            monospace;
        text-shadow: 0 0 6px #1a7a3a;
    }

    header,
    .body {
        position: relative;
        z-index: 1;
    }

    header {
        display: flex;
        
    }

    .lines {
        position: absolute;
        inset: 0;
        z-index: 2;
        overflow: hidden;
        pointer-events: none;
    }

    .lines::after {
    content: '';
        position: absolute;
        left: 0;
        right: 0;
        top: -25vh;
        height: 25vh;
        background: linear-gradient(to bottom, transparent, rgb(92 242 176 / 0.07), transparent);
        animation: beam 12s linear infinite;
    }

    @keyframes beam {
        to {
            transform: translateY(150vh);
        }
    }

</style>

<div class="crt">
    <header>
        <span>SEVASTOPOL // TERMINAL</span>
        <span>USER: RIO</span>
    </header>

    <div class="body">
        <nav>
            <div class="item on">ABOUT</div>
            <div class="item">WORK</div>
            <div class="item">LINKS</div>
        </nav>
        <section>
            <h1>RIO O'DWYER</h1>
            <span class="cursor"></span>
        </section>
    </div>

    <div class="lines"></div>
</div>
