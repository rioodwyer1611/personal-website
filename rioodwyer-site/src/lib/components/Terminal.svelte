<script lang="ts">
    import { marked } from 'marked';
	import path from 'path';

    // Let it be known that this is tutorial code.
    // Marked is such a strange and uniqye thing that I will learn at some point.
    const files = import.meta.glob('../posts/**/*.md', {
        query: '?raw',
        import: 'default',
        eager: true
    });

    function parse(raw: string) {
        const match = /^---\r?\n([\s\S]*?)\r?\n---\r?\n?([\s\S]*)$/.exec(raw.trim());
        const meta = match?.[1] ?? '';
        const body = match?.[2] ?? raw;
        const title = /^title:\s*(.+)$/m.exec(meta)?.[1]?.trim() ?? 'UNTITLED';
        return { title, body };
    }

    const folders = Object.entries(files)
        .sort(([a], [b]) => a.localeCompare(b))
        .reduce<{ name: string; posts: { title: string; body: string }[] }[]>((list, [path, raw]) => {
            const dir = path.split('/').at(-2) ?? '';
            const name = dir.replace(/^\d+-/, '').replace(/-/g, ' ').toUpperCase();
            let group = list.find((item) => item.name === name);
            if (!group) {
                group = { name, posts: [] };
                list.push(group);
            }
            group.posts.push(parse(raw as string));
            return list;
        }, []);

    let folder = $state(-1);
    let post = $state(-1);

    let titles = $derived(folder < 0 ? [] : folders[folder].posts);
    let hit = $state('');

    let open = $state(false);

    const CLOSETIME = 280;
    const BLIPTIME = 100;

    const VIDEO = /\.(mp4|webm|mov)(#t=[\d.]+)?$/i;

    let phase = $state<'idle' | 'out' | 'in'>('idle');

    let { onvideostart, onvideostop }: {
        onvideostart?: () => void;
        onvideostop?: () => void;
    } = $props();

    function chooseFolder(index: number) {
        const audio = new Audio('/audio/crash_sounds/beep.mp3');
        audio.volume = 0.3;
        void audio.play();

        swap(() => {
            if (open) {
                open = false;
                focus = -1;
            }

            folder = index;
            post = 0;
        });
    }

    function choosePost(index: number) {
        const same = post === index;
        const audio = new Audio('/audio/crash_sounds/beep.mp3');
        audio.volume = 0.3;
        void audio.play();


        swap(() => {
            if (same && open) {
                open = false;
                focus = -1;
                return;
            }

            post = index;
            open = same;
            focus = -1;
        });
    }

    function unfold(node: HTMLElement, { duration = CLOSETIME }: { duration?: number } = {}) {
        return {
            duration,
            css: (t: number) => `transform: scaleY(${t}); transform-origin: center;`
        };
    }

    function swap(apply: () => void) {
        phase = 'out';
        setTimeout(() => {
            apply();
            phase = 'in';
            setTimeout(() => {
                phase = 'idle';
            }, 100);
        }, 100);
    }

    function photos(body: string) {
        return [...body.matchAll(/!\[([^\]]*)\]\(([^)]+)\)/g)].map((match) => ({
            alt: match[1],
            src: match[2]
        }));
    }

    function textOnly(body: string) {
        return body.replace(/!\[[^\]]*\]\([^)\s]+(?:\s+"[^"]*")?\)/g, '');
    }

    function media(body: string) {
        return [...body.matchAll(/!\[([^\]]*)\]\(([^)\s]+)(?:\s+"([^"]*)")?\)/g)].map((match) => ({
            alt: match[1],
            src: match[2],
            note: match[3] ?? '',
            kind: VIDEO.test(match[2]) ? 'video' as const : 'image' as const
        }));
    }

    let film = $derived(media(titles[post]?.body ?? ''));
    let focus = $state(-1);
    let html = $derived(marked.parse(textOnly(titles[post]?.body ?? ''), { async: false }) as string);

    function show(index: number) {
        const audio = new Audio('/audio/crash_sounds/beep.mp3');
        audio.volume = 0.3;
        void audio.play();

        swap(() => {
            focus = focus === index ? -1 : index;
        });
    }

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
        align-self: stretch;
        flex-direction: column;
        justify-content: flex-end;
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

    .folder.out::after {
        opacity: 0;
    }

    .folder.in::after {
        animation: pick-in 100ms steps(1);
    }

    .folder.on {
        position: relative;
        border-width: 2px 10px;
        color: #e7ffe3;
    }
    
    .folder.on::after {
        content: '';
        position: absolute;
        top: 50%;
        left: calc(100% + 10px);
        width: 0.6rem;
        height: 2px;
        transform: translateY(-50%);
        background: #e7ffe3
    }

    .label {
        margin: 0;
        line-height: 1;
        font-family: 'jixellation', monospace;
        font-size: 20px;
        letter-spacing: 0.05em;
    }

    .dock {
        --lift: 0px;
        --post-y: calc(var(--post) * (5.5vh + 0.85rem) + 2.75vh);
        --folder-y: calc(var(--folder) * (17vh + 0.85rem) + 8.5vh + var(--lift));
        display: flex;
        align-items: flex-start;
        gap: 1.25rem;
        width: 100%;
    }

    .dock.reading {
        --lift: 4rem;
    }

    .dock.reading .posts {
        margin-top: calc(20px + 0.85rem - var(--lift));
    }

    .posts {
        position: relative;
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
        right: calc(100% + 2px);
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

    .posts::before {
        content: '';
        position: absolute;
        left: calc(0.6rem - 1.25rem);
        width: 2px;
        transform: translateX(-1px);
        top: calc(2.75vh - 1px);
        height: calc((var(--count) - 1) * (5.5vh + 0.85rem) + 2px);
        background: repeating-linear-gradient(
            to bottom,
            #3aa153 0 4px,
            transparent 4px 8px
        );
    }

    .posts::after {
        content: '';
        position: absolute;
        left: calc(0.6rem - 1.25rem);
        width: 2px;
        transform: translateX(-1px);
        top: calc(min(var(--post-y), var(--folder-y)) - 1px);
        height: max(0px, calc(max(var(--post-y), var(--folder-y)) - min(var(--post-y), var(--folder-y)) + 2px));
        background: #e7ffe3;
    }

    .post.on {
        background: rgb(58 161 83 / 0.4);
        color: #e7ffe3;
        border-color: #e7ffe3;
    }

    .post.on::after {
        content: '';
        position: absolute;
        right: calc(100% + 2px);
        top: 50%;
        width: calc(1.25rem - 0.6rem);
        height: 2px;
        transform: translateY(-50%);
        background: #e7ffe3;
    }

    .posts.hit::before,
    .posts.hit::after,
    .folder.hit::after,
    .post.hit::before,
    .post.hit::after {
        animation: pick 200ms steps(2, end);
    }

    .posts.out,
    .posts.out::before,
    .posts.out::after {
        opacity: 0;
    }

    .posts.in {
        animation: pick-in 100ms steps(1);
    }

    .reader {
        position: relative;
        flex: 0 0 70vh;
        height: 70vh;
        max-height: 70vh;
        min-height: 0;
        overflow: auto;
        margin: 0 0 1rem 0;
        border: 2px solid #3aa153;
        font-family: 'pixelifysans', monospace;
        font-size: 18px;
        letter-spacing: 0.04em;
        line-height: 1.4;
        color: #e7ffe3;
        margin-top: 0.85rem;
        display: flex;
        flex-direction: column;
        overflow: hidden;
        transform-origin: center;
    }

    .reader::after {
        content: '';
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        height: 1.5rem;
        background: #3aa153;
        z-index: 1;
    }

    .reader-body {
        flex: 1 1 auto;
        min-height: 0;
        overflow-x: hidden;
        overflow-y: scroll;
        margin-top: 1.5rem;
        padding: 2.25rem 1.25rem 1rem;
    }

    .reader-body :global(p) {
        margin: 0 0 0.85rem;
        overflow-wrap: anywhere;
    }

    .reader-body::-webkit-scrollbar,
    .film::-webkit-scrollbar {
        width: 1.5rem;
        height: 1.5rem;
        background: #2c4e2b;
    }

    .reader-body::-webkit-scrollbar-track,
    .film::-webkit-scrollbar-track {
        background: #2c4e2b;
        border-radius: 0;
    }

    .reader-body::-webkit-scrollbar-thumb,
    .film::-webkit-scrollbar-thumb {
        background: #3aa153;
        border-radius: 0;
    }

    .reader-body::-webkit-scrollbar-button,
    .film::-webkit-scrollbar-button {
        display: none;
    }
    
    .reader-body::-webkit-scrollbar-corner,
    .film::-webkit-scrollbar-corner {
        background: #2c4e2b;
    }

    .reader-body :global(a) {
        color: #e7ffe3;
        text-decoration: underline;
    }

    .hit {
        animation: pick 200ms steps(2, end);
    }

    .film {
        display: flex;
        gap: 0.6rem;
        flex: 0 0 auto;
        height: 10rem;
        padding: 0.55rem 0.75rem;
        overflow-x: scroll;
        overflow-y: hidden;
        border-top: 2px solid #3aa153;
    }

    .stage {
        flex: 1 1 0;
        min-height: 0;
        min-width: 0;
        margin-top: 1.5rem;
        padding: 1rem;
        overflow: hidden;
        box-sizing: border-box;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        gap: 0.75rem;
    }

    .stage img,
    .stage video {
        display: block;
        max-width: 100%;
        max-height: 100%;
        object-fit: contain;
        border: 2px solid #3aa153;
    }

    .film button {
        flex: 0 0 auto;
        height: 100%;
        padding: 0;
        border: 2px solid #3aa153;
        background: none;
    }

    .film button.on {
        border-color: #e7ffe3;
    }

    .film img,
    .film video {
        height: 100%;
        width: auto;
        display: block;
        object-fit: cover;
    }

    .frame img,
    .frame video {
        display: block;
        width: auto;
        height: auto;
        min-width: 0;
        min-height: 0;
        max-width: 100%;
        max-height: 100%;
        object-fit: contain;
        border: 2px solid #3aa153
    }

    .frame {
        flex: 1 1 0;
        min-width: 0;
        min-height: 0;
        width: 100%;
        display: grid;
        place-items: center;
        overflow: hidden;
    }

    .reader-body.out,
    .stage.out,
    .film.out {
        opacity: 0;
    }

    .reader-body.in,
    .stage.in,
    .film.in {
        animation: pick-in 100ms steps(1);
    }

    .caption {
        flex: 0 0 auto;
        width: 100%;
        text-align: center;
        color: #e7ffe3;
    }

    .caption p {
        margin: 0;
    }

    .caption-title {
        letter-spacing: 0.06em;
    }

    .close {
        position: absolute;
        top: 0;
        right: 0;
        z-index: 2;
        width: 1.5rem;
        height: 1.5rem;
        padding: 0;
        border: 0;
        background: #2c4e2b;
        color: #e7ffe3;
        font-family: 'jixellation', monospace;
        font-size: 16px;
        line-height: 1.5rem;
        cursor: pointer;
    }

    .reader-body :global(ul),
    .reader-body :global(ol) {
        margin: 0 0 0.85rem 1.25rem;
        padding-left: 1.25rem;
    }

    .reader-body :global(ul) {
        list-style: '▸ ';
    }

    .reader-body :global(ol) {
        list-style: decimal;
    }

    .reader-body :global(li) {
        margin: 0.2rem 0;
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

    @keyframes pick {
        50% {
            opacity: 0;
        }
    }

    @keyframes unfold {
        from {
            transform: scaleY(0);
        }
        to {
            transform: scaleY(1);
        }
    }

    @keyframes fold {
        from {
            transform: scaleY(1);
        }
        to {
            transform: scaleY(0);
        }
    }

    @keyframes pick-in {
        from {
            opacity: 0;
        }
    }

    @supports not selector(::-webkit-scrollbar) {
        .reader-body,
        .film {
            scrollbar-color: #3aa153 #2c4e2b;
            scrollbar-width: auto;
        }
    }

</style>

<div class="crt">
    <header>
        <div class="bar">PERSONAL TERMINAL</div>
    </header>

    <div class="body">
        <div class="dock"
        class:reading={open}
        style:--folder={folder}
        style:--post={open ? 0 : post}
        style:--count={open ? 1 : titles.length}
        >
            <nav class="folders">
                <p class="label">FOLDERS</p>
                {#each folders as item, i (item.name)}
                    <button
                        type="button"
                        class="folder"
                        class:hit={hit === 'folder-' + i}
                        class:on={folder === i}
                        class:below={folder === i && post > 0}
                        class:in={phase === 'in' && !open}
                        class:out={phase === 'out' && !open}
                        onclick={() => chooseFolder(i)}>
                        {item.name}
                    </button>
                {/each}
            </nav>
            {#if folder >= 0 && titles.length}
                <section 
                class="posts"
                class:hit={hit !== ''}
                class:out={phase === 'out' && !open}
                class:in={phase === 'in' && !open}>
                    {#if open}
                        <button
                            type="button"
                            class="post on"
                            onclick={() => choosePost(post)}>
                            {titles[post].title}
                        </button>
                        <article class="reader" in:unfold>
                            {#if focus >= 0}
                                <button 
                                    type="button" 
                                    class="close" 
                                    onclick={() => show(-1)} 
                                    aria-label="Back to post">
                                    X
                                </button>
                                <div class="stage"
                                    class:out={phase === 'out'}
                                    class:in={phase === 'in'}>
                                    <div class="frame">
                                    {#if film[focus].kind === 'video'}
                                        <!-- svelte-ignore a11y_media_has_caption-->
                                        <video src={film[focus].src.split('#')[0]} 
                                        controls 
                                        autoplay
                                        onplay={() => onvideostart?.()}
                                        onpause={() => onvideostop?.()}
                                        onended={() => onvideostop?.()}
                                        ></video>
                                    {:else}
                                        <img src={film[focus].src} alt={film[focus].alt} />
                                    {/if}
                                    </div>
                                    <div class="caption">
                                        <p class="caption-title">
                                            {film[focus].alt}
                                        </p>
                                        {#if film[focus].note}
                                            <p>
                                                {film[focus].note}
                                            </p>
                                        {/if}
                                    </div>
                                </div>
                            {:else}
                                <div 
                                    class="reader-body"
                                    class:out={phase === 'out'}
                                    class:in={phase === 'in'}>
                                    {@html html}
                                </div>
                            {/if}
                            {#if film.length}
                                <div class="film"
                                    class:out={phase === 'out'}
                                    class:in={phase === 'in'}>
                                    {#each film as pic, i (pic.src)}
                                        <button
                                            type="button"
                                            class:on={focus === i}
                                            onclick={() => show(i)}>
                                            {#if pic.kind === 'video'}
                                                <!-- svelte-ignore a11y_media_has_caption -->
                                                <video src={pic.src.includes('#t=') ? pic.src : `${pic.src}#t=1`} muted preload="metadata" playsinline></video>
                                            {:else}
                                                <img src={pic.src} alt={pic.alt} loading="lazy" decoding="async"/>
                                            {/if}
                                        </button>
                                    {/each}
                                </div>
                            {/if}
                        </article>
                    {:else}
                        {#each titles as title, i (title.title)}
                            <button
                                type="button"
                                class="post"
                                class:hit={hit === 'post-' + i || hit.startsWith('folder-')}
                                class:on={post === i}
                                onclick={() => choosePost(i)}>
                                {title.title}
                            </button>
                        {/each}
                    {/if}
                </section>
            {/if}
        </div>
    </div>

    <div class="lines"></div>
</div>
