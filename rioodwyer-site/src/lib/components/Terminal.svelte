<style>
    .bar {
        width: 100%;
        height: 2.5rem;
        display: flex;
        align-items: center;
        justify-content: flex-start;
        padding-left: 1.5rem;
        font-size: 24px;
        font-family: 'jixellation', monospace;
        background: #3aa153;
        color: #0b100d;
        text-align: center;
        letter-spacing: 0.2em;
        text-shadow: none;
    }

    .crt {
        position: fixed;
        inset: 0;
        display: flex;
        flex-direction: column;
        background: #020806;
        color: #3aa153;
    }

    header,
    .body {
        display: flex;
        margin-left: auto;
        align-self: stretch
    }

    header {
        width: 100%;
        
    }

    @keyframes beam {
        to {
            transform: translateY(150vh);
        }
    }

</style>

<div class="crt">
    <header>
        <div class="bar">PERSONAL TERMINAL</div>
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
