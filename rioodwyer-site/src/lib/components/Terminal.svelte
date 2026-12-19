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

    let folder = $state(0);
    let post = $state(0);

    let titles = $derived(folders[folder].posts);
    let hit = $state('');

    let open = $state(false);
    let html = $derived(marked.parse(titles[post]?.body ?? '', { async: false }) as string);

    function blip(id: string, apply: () => void) {
        hit = '';
        requestAnimationFrame(() => {
            hit = id;
            setTimeout(apply, 100)
        });

        const audio = new Audio('/audio/crash_sounds/beep.mp3');
        audio.volume = 0.3;
        void audio.play();
    }

    function chooseFolder(index: number) {
        folder = index;
        post = 0;
        blip('folder-' + index, () => {
            folder = index;
            post = 0;
            open = false;
        });
    }

    function choosePost(index: number) {
        const same = post === index;
        blip('post-' + index, () => {
            post = index;
            open = same ? !open : false;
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
        --post-y: calc(var(--post) * (5.5vh + 0.85rem) + 2.75vh);
        --folder-y: calc(var(--folder) * (17vh + 0.85rem) + 8.5vh);
        display: flex;
        align-items: flex-start;
        gap: 1.25rem;
        width: 100%;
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
        transform: translate(-1px, -1px);
        top: 2.75vh;
        height: calc((var(--count) - 1) * (5.5vh + 0.85rem));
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
        transform: translate(-1px, -1px);
        top: min(var(--post-y), var(--folder-y));
        height: max(0px, calc(max(var(--post-y), var(--folder-y)) - min(var(--post-y), var(--folder-y))));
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

    .reader {
        flex: 1;
        overflow: auto;
        margin-bottom: 1.5rem;
        font-family: 'jixellation', monospace;
        font-size: 18px;
        line-height: 1.4;
    }

    .hit {
        animation: pick 200ms steps(2, end);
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

</style>

<div class="crt">
    <header>
        <div class="bar">PERSONAL TERMINAL</div>
    </header>

    <div class="body">
        <div class="dock"
        style:--folder={folder}
        style:--post={post}
        style:--count={titles.length}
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
                        onclick={() => chooseFolder(i)}>
                        {item.name}
                    </button>
                {/each}
            </nav>
            {#if titles.length}
                <section class="posts">
                    {#each titles as title, i (title.title)}
                        <button
                            type="button"
                            class="post"
                            class:hit={hit === 'post-' + i}
                            class:on={post === i}
                            onclick={() => choosePost(i)}>
                            {title.title}
                        </button>
                    {/each}
                </section>
            {/if}
            {#if open}
                <article class="reader">
                    {@html html}
                </article>
            {/if}
        </div>
    </div>

    <div class="lines"></div>
</div>
