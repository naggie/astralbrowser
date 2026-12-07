<script lang="ts">
    import { hash, navigateHash } from './stores';
    import LsDir from './LsDir.svelte';
    import { joinPath } from './util';
    import SearchEngineWorker from './searchengineworker?worker&inline';
    import SearchResultsView from './SearchResultsView.svelte';
    import { onMount, untrack } from 'svelte';

    let { mountPoint }: { mountPoint: string } = $props();

    let input: HTMLInputElement;

    // mountPoint is fixed at mount time; untrack avoids a spurious reactivity warning
    const indexUrl = new URL(joinPath(untrack(() => mountPoint), '.index.txt'), window.location.origin).href;
    let searchResults: Result[] = $state([]);
    let searchReport: ProgressReport | undefined = $state(undefined);
    let searchError: string = $state("");
    // The URL hash is the single source of truth. A leading "?" means a global
    // search ("#?term"); anything else is a directory path. Search is not
    // path-scoped, so no path is kept in the URL while searching.
    const isSearchHash = (h: string) => h.startsWith("?");
    const hashToQuery = (h: string) => isSearchHash(h) ? h.slice(1) : "";
    const hashToPath = (h: string) => isSearchHash(h) ? "/" : joinPath('/', h, '/');

    let query: string = $state("");
    let path: string = $derived(hashToPath($hash));
    // Directory to return to when a search is cleared, captured on entry.
    let preSearchHash: string = "";

    const searchEngineWorker = new SearchEngineWorker();
    searchEngineWorker.onmessage = (e) => {
        const response: WorkerResponse = e.data;

        switch(response.type) {
            case "result":
                searchResults = [...searchResults, response.result];
                searchError = "";
                break;
            case "progressUpdate":
                searchReport = response.report;
                break;
            case "invalidateResults":
                searchResults = [];
                break;
            case "error":
                searchError = response.error;
                break;
            default:
                throw new Error("Unknown worker response");
        }
    }
    searchEngineWorker.postMessage({type:"init", indexUrl: indexUrl, resultLimit: 100});

    function handlePathSubmit(e: SubmitEvent) {
        const form = e.target as HTMLFormElement;
        window.location.hash = joinPath("/", (form.elements as any)["path"].value, "/");
    }

    function handleSearchInput(e: Event) {
        const value = (e.currentTarget as HTMLInputElement).value;
        const entering = query === "" && value !== "";
        if (entering) preSearchHash = $hash;  // remember directory to restore
        query = value;
        if (value)
            // Push one history entry when search begins, then replace it on each
            // keystroke so typing doesn't flood the back stack.
            navigateHash("?" + encodeURIComponent(value), !entering);
        else
            navigateHash(preSearchHash, true);  // restore directory in place
    }

    // Keep search box in sync with the hash for back/forward and deep links.
    $effect(() => {
        query = hashToQuery($hash);
    });

    $effect(() => {
        searchEngineWorker.postMessage({type:"newSearch", query: query});
    });

    $effect(() => {
        if (query) {
            searchEngineWorker.postMessage({type:"buildIndex"});
        }
    });

    // GitHub-style shortcut: "t" focuses search unless an input is already focused.
    function handleKeydown(e: KeyboardEvent) {
        if (e.key !== "t" || e.ctrlKey || e.metaKey || e.altKey) return;
        const el = document.activeElement;
        if (el instanceof HTMLInputElement || el instanceof HTMLTextAreaElement) return;
        e.preventDefault();  // stop "t" landing in the box
        input.focus();
    }

    onMount(() => {
        input.focus();
    });
</script>

<svelte:window onkeydown={handleKeydown} />

<div id="astralbrowser-toolbar">
    <form id="astralbrowser-toolbar-path" onsubmit={(e) => { e.preventDefault(); handlePathSubmit(e); }}>
        <input type="text" value={query && "Search results" || path} name="path" spellcheck="false" disabled={!!query}>
        <input type="submit" hidden />
    </form>
    <!-- .search is aerogel's search card (static/css/search.css), as
         monitorlizard's. The demo's global.css carries a copy -->
    <form id="astralbrowser-toolbar-search" class="search" onsubmit={(e) => e.preventDefault()}>
        <input type="search" value={query} oninput={handleSearchInput} name="query" placeholder="Search [t]" spellcheck="false" autocomplete="off" bind:this={input} />
        <input type="submit" hidden />
    </form>
</div>

{#if query}
<!-- Result links are #-anchors; the hash effect exits search when clicked. -->
<SearchResultsView results={searchResults} report={searchReport} error={searchError} mountPoint={mountPoint} />
{:else}
<LsDir mountPoint={mountPoint} path={path} />
{/if}

<style>
    /* hack: assumes mount target has id="astralbrowser". All round, not
       just at the sides: with 0 at the top the demo's toolbar touched the
       box's top edge (aerogel gives #centre > div no padding either) */
    :global(#astralbrowser) {
        padding: 20px;
    }

    /* centred: the search card is 52px tall, the path input shorter */
    :global(#astralbrowser-toolbar) {
        display:flex;
        align-items: center;
    }

    :global(#astralbrowser-toolbar input) {
        width:100%;
    }

    :global(#astralbrowser-toolbar-path) {
        width:70%;
    }

    :global(#astralbrowser-toolbar-search) {
        width:30%;
    }

    /* phones: search full width above the path */
    @media (max-width: 700px) {
        :global(#astralbrowser-toolbar) {
            flex-direction: column;
        }

        :global(#astralbrowser-toolbar-path),
        :global(#astralbrowser-toolbar-search) {
            width: 100%;
        }

        :global(#astralbrowser-toolbar-search) {
            order: -1;
        }
    }

    :global(#astralbrowser-toolbar form input[name=path]),
    :global(#astralbrowser-toolbar form input[name="path"]:focus) {
        border: none!important;
        background: transparent;
        color: var(--heading);
        box-shadow: none;
        padding-left: 0;
        /* aerogel's input margin (8px 0) would push the text below centre */
        margin: 0;
    }
</style>
