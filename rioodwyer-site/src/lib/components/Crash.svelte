<div class="screen">
    <p>Loading SimulacRio</p>
    <p>[#########.......] 67%</p>
    <span class="cursor"></span>

    <div class="lines"></div>
    <div class="glass"></div>
</div>

<style>
    .lines {
        position: absolute;
        inset: 0;
        pointer-events: none;
        background:
            repeating-linear-gradient(to bottom, rgb(0 0 0 / 0.15) 0 4px, transparent 4px 10px);

    }

    .cursor {
        display: inline-block;
        width: 0.65rem;
        height: 1.1em;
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
        white-space: pre;
        text-shadow:
            0 0 3px rgb(92 242 176 / 0.9),
            0 0 10px rgb(92 242 176 / 0.8);
    }

    p {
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