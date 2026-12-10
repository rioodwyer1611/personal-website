<script lang="ts">
	import Crash from '#lib/components/Crash.svelte'
	import Terminal from '#lib/components/Terminal.svelte';
	import Boot from '#lib/components/Boot.svelte';

	type Stage = 'boot' | 'crash' | 'terminal';
	let stage: Stage = $state('boot');
	let context: AudioContext | undefined = $state();
	let audio: HTMLAudioElement | undefined;
	let current = '';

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

	function boot() {
		if (context) {
			return;
		}

		context = new AudioContext();
		void context.resume();

		current = pick();
		audio = new Audio(current);
		const source = context.createMediaElementSource(audio);

		const low = context.createBiquadFilter();
		low.type = 'lowpass';
		low.frequency.value = 1600;

		const gain = context.createGain();
		gain.gain.value = 0.45;

		source.connect(low).connect(gain).connect(context.destination);

		audio.addEventListener('ended', () => {
			if (!audio) {
				return;
			}

			current = pick(current);
			audio.src = current;
			audio.play().catch((error) => console.error('Music failed:', error));

		});

		const unlocking = audio.play();
		audio.pause();
		unlocking.catch(() => {});

		stage = 'crash';
	}

	function startMusic() {
		stage = 'terminal';

		if(!audio) {
			return;
		}

		audio.currentTime = 0;
		audio.play().catch((error) => console.error('Music failed', error));
	}

</script>

{#if stage === 'boot'}
	<Boot onboot={boot}/>
{:else if stage === 'crash' && context}
	<Crash {context} ondone={startMusic} />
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