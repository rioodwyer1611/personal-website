<script lang="ts">
</script>

<style>
    .bar {
        width: 100%;
        height: 2rem;
        position: relative;
        display: flex;
        align-items: center;
        justify-content: flex-start;
        padding-left: 1.5rem;
        font-size: 20px;
        font-family: 'jixellation', monospace;
        background: #3aa153;
        color: #0b100d;
        text-align: center;
        letter-spacing: 0.05em;
        text-shadow: none;
    }

    .bar::after {
        content: '';
        position: absolute;
        right: 0.4rem;
        top: 50%;
        width: 1.5rem;
        height: 1.5rem;
        transform: translateY(-50%);
        background: #2c4e2b;
    }

    .crt {
        position: fixed;
        inset: 0;
        display: flex;
        flex-direction: column;
        background: #18301A;
        color: #3aa153;
        animation: appear 1200ms ease;
    }

    .body {
        display: flex;
        margin-left: auto;
        align-self: stretch
    }

    header {
        width: 100%;
        align-self: stretch;
        display: flex;
        box-sizing: border-box;
        padding: 0.75rem 1.25rem 0 1.5rem;
    }

    .body {
        display: flex;
        flex: 1;
        padding: 1.25rem 1.5rem 1.5rem;
        align-self: stretch;
        margin-left: 0;
        width: 100%;
        align-items: flex-end;
    }

    .folders {
        display: flex;
        flex-direction: column;
        gap: 0.85rem;
        width: min(22rem, 28vw);
    }

    .folder {
        position: relative;
        height: 17vh;
        border: 2px solid currentColor;
        padding: 0.75rem 0.85rem;
        font-family: 'jixellation', monospace;
        font-size: 18px;
        letter-spacing: 0.05em;
    }

    .folder.on {
        position: relative;
        border-width: 2px 10px;
        color: #e7ffe3;
    }

    .folder.on::before {
        content: '';
        position: absolute;
        top: 50%;
        left: calc(100% + 10px + 0.6rem);
        width: 2px;
        height: calc(5.25vh + 1.7rem);
        background: repeating-linear-gradient(
            to bottom,
            #3aa153 0 4px,
            transparent 4px 8px
        );
    }
    
    .folder.on::after {
        content: '';
        position: absolute;
        top: calc(5.5vh / 2 - 2px);
        left: calc(100% + 10px);
        width: 1.25rem;
        height: calc(50% - 5.5vh / 2 + 2px);
        background:
            linear-gradient(#e7ffe3, #e7ffe3) left bottom / 0.6rem 2px no-repeat,
            linear-gradient(#e7ffe3, #e7ffe3) 0.6rem bottom / 2px 100% no-repeat;
    }

    .label {
        margin: 0;
        line-height: 1;
        font-family: 'jixellation', monospace;
        font-size: 20px;
        letter-spacing: 0.05em;
    }

    .dock {
        display: flex;
        align-items: flex-start;
        gap: 1.25rem;
        width: 100%;
    }

    .posts {
        display: flex;
        flex-direction: column;
        gap: 0.85rem;
        flex: 1;
        margin-top: calc(20px + 0.85rem);
    }

    .post {
        position: relative;
        padding-left: 1rem;
        height: 5.5vh;
        border: 2px solid currentColor;
        display: flex;
        align-items: center;
        font-family: 'jixellation', monospace;
        font-size: 18px;
        letter-spacing: 0.05em;
    }

    .post:not(.on)::before {
        content: '';
        position: absolute;
        right: 100%;
        top: 50%;
        width: calc(1.25rem - 0.6rem);
        height: 2px;
        transform: translateY(-1px);
        background:
            repeating-linear-gradient(
                to right,
                #3aa153 0 4px,
                transparent 4px 8px
            );
    }

    .post.on {
        background: rgb(58 161 83 / 0.4);
        color: #e7ffe3;
        border-color: #e7ffe3;
    }

    .post.on::after {
        content: '';
        position: absolute;
        right: 100%;
        top: 50%;
        width: calc(1.25rem - 0.6rem);
        height: 2px;
        transform: translateY(-50%);
        background: #e7ffe3;
    }

    @keyframes beam {
        to {
            transform: translateY(150vh);
        }
    }

    @keyframes appear {
        from {
            opacity: 0;
        }
    }

</style>

<div class="crt">
    <header>
        <div class="bar">PERSONAL TERMINAL</div>
    </header>

    <div class="body">
        <div class="dock">
            <nav class="folders">
                <p class="label">FOLDERS</p>
                <div class="folder on">ABOUT ME</div>
                <div class="folder">PROJECTS</div>
                <div class="folder">EXPERIENCE</div>
                <div class="folder">FIELD LOG</div>
            </nav>
            <section class="posts">
                <div class="post on">A QUICK INTRODUCTION</div>
                <div class="post">WHAT AM I UP TO?</div>
                <div class="post">GET IN CONTACT</div>
            </section>
        </div>
    </div>

    <div class="lines"></div>
</div>
