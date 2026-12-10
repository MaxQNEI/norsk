<script>
    import { onDestroy, onMount } from "svelte";
    import { GameInfoByKey } from "#lib/games.js";
    import { locale } from "#lib/i18n/i18n.js";

    import Formula from "#lib/formula.js";

    const GameInfo = GameInfoByKey("formula");

    /** @type {number} */
    let aspect = $state(window.innerWidth / window.innerHeight);

    /** @type {ResizeObserver} */
    let ro;
    onMount(() => {
        ro = new ResizeObserver(() => onresize());
        ro.observe(document.body);
    });

    onDestroy(() => {
        ro.disconnect();
    });

    function onresize() {
        aspect = window.innerWidth / window.innerHeight;
    }
</script>

<div class="formula" style="--window-aspect: {aspect}">
    <div class="title">
        <h4 class="breadcrumbs">
            <a href="/">&larr; {"TIL STARTSIDEN"}</a>
        </h4>

        <h1>{GameInfo.title[$locale]}</h1>
    </div>

    <div class="content">
        <div class="symbols">
            {#each Object.entries(Formula.symbols) as [sKey, { name, role }]}
                <p>
                    {sKey} - {name}<br />
                    <i>{role}</i>
                </p>
            {/each}
        </div>

        <div class="patterns">
            {#each Formula.patterns as { formula, example: { breakdown } }, index}
                <p>
                    {index + 1}. <b>{formula.join(" + ")}</b><br />
                    <i>
                        {@html breakdown
                            .map(({ tag, token }) => `${tag}:<span style="text-decoration: underline;">${token}</span>`)
                            .join(" ")}.
                    </i>
                </p>
            {/each}
        </div>
    </div>
</div>

<style>
    .formula {
        display: grid;
        justify-content: center;
        grid-gap: 16px;

        max-width: 360px;
        text-align: center;
    }

    .breadcrumbs {
        padding: 20px;
    }

    .content {
        padding: 20px;
        border-radius: 20px;
        background-color: var(--background-transparent-color);

        display: grid;
        grid-gap: 16px;

        max-width: 360px;
        height: 550px;
        max-height: calc(100dvh - 40px);
        overflow: auto;
        aspect-ratio: var(--window-aspect);

        text-align: left;
    }

    .symbols,
    .patterns {
        display: grid;
        grid-gap: 8px;
    }

    @media (max-width: 360px) {
        .formula {
            width: calc(100dvw - 40px);
        }
    }
</style>
