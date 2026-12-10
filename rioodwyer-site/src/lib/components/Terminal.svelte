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
