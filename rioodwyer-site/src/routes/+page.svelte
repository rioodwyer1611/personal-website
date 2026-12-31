<script lang="ts">
	import { onMount } from 'svelte';

	import Crash from '#lib/components/Crash.svelte'
	import Terminal from '#lib/components/Terminal.svelte';
	import Boot from '#lib/components/Boot.svelte';

	type Stage = 'boot' | 'crash' | 'terminal';
	let ready = $state(false);
	let stage: Stage = $state('boot');
	let context: AudioContext | undefined = $state();
	let audio: HTMLAudioElement | undefined;
	let current = '';
	let musicGain: GainNode | undefined;

	const TRACKS = [
        '/audio/one.mp3',
        '/audio/two.mp3',
        '/audio/three.mp3',
        '/audio/four.mp3',
        '/audio/five.mp3',
        '/audio/six.mp3',
    ]

	const INTRO_KEY = 'intro';
	const INTRO_MS = 10 * 60 * 1000;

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
		gain.gain.value = 0;
		musicGain = gain;

		source.connect(low).connect(gain).connect(context.destination);

		audio.addEventListener('ended', () => {
			if (!audio) {
				return;
			}

			current = pick(current);
			audio.src = current;
			audio.play().catch((error) => console.error('Music failed:', error));

		});

		audio.muted = true;
		audio.play().then(() => {
			if (!audio) {
				return;
			}
			audio.pause();
			audio.currentTime = 0;
			audio.muted = false;
		}).catch(() => {});

		stage = 'crash';
	}

	function startMusic() {
		sessionStorage.setItem(INTRO_KEY, String(Date.now()));
		stage = 'terminal';

		if(!audio) {
			return;
		}

		if (musicGain) {
			musicGain.gain.value = 0.45;
		}

		audio.muted = false;
		audio.play().catch((error) => console.error('Music failed', error));
	}

	function pauseMusic() {
		audio?.pause();
	}

	function resumeMusic() {
		if (!audio || stage !== 'terminal') {
			return;
		}

		audio.play().catch((error) => console.error('Music failed', error));
	}

	onMount(() => {
		const seen = Number(sessionStorage.getItem(INTRO_KEY) ?? 0);
		if (seen && Date.now() - seen < INTRO_MS) {
			stage = 'terminal';
		}
		ready = true;
	})

</script>
{#if !ready}
	<!-- Shows blank so when skipping crash, doesn't load the boot screen. -->
{:else if stage === 'boot'}
	<Boot onboot={boot}/>
	<!-- <Terminal onvideostart={pauseMusic} onvideostop={resumeMusic}/> -->
{:else if stage === 'crash' && context}
	<Crash {context} ondone={startMusic} />
{:else}
	<Terminal onvideostart={pauseMusic} onvideostop={resumeMusic}/>
{/if}

<div class="lines"></div>
<div class="glass"></div>

<style>
	.lines {
        position: fixed;
		z-index: 2;
        inset: 0;
        pointer-events: none;
        background:
            repeating-linear-gradient(to bottom, rgb(0 0 0 / 0.15) 0 2px, transparent 2px 4px);
        animation: roll 3s linear infinite;
    }

	.glass {
        position: fixed;
		z-index: 2;
        inset: 0;
        background: radial-gradient(ellipse at center, transparent 55%, rgb(0 0 0 / 0.75));
        pointer-events: none;
    }


	@keyframes roll {
        to {
            background-position: 0 10px;
        }
    }
	
</style>