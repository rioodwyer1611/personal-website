<script lang="ts">
    let { onboot }: { onboot: () => void } = $props();
</script>

<svelte:window onkeydown={onboot} onclick={onboot} />

<style>
    .signin {
        display: grid;
        place-items: center;
        padding: 0;
    }

    .bar {
        width: 60%;
        height: 30%;
        display: grid;
        place-items: center;
        padding: 0.64rem 0;
        font-size: clamp(1.5rem, 5vw, 3.75rem);
        font-family: 'Tiny5', monospace;
        background: #b6ff3b;
        color: #0b100d;
        text-align: center;
        letter-spacing: 0.2em;
        text-shadow: none;
        animation: pulse 1.75s steps(1) infinite;
    }

    @keyframes pulse {
        50% {
            color: transparent;
        }
    }
</style>


<div class="screen signin">
    <p class="bar">PRESS ANY KEY TO BOOT</p>
</div>
