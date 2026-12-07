<script lang="ts">
    import { hash, navigateHash } from './stores';
    import LsDir from './LsDir.svelte';
    import { joinPath } from './util';
    import SearchEngineWorker from './searchengineworker?worker&inline';
    import SearchResultsView from './SearchResultsView.svelte';
    import { flushSync, onMount, untrack } from 'svelte';

    let { mountPoint }: { mountPoint: string } = $props();

    let input: HTMLInputElement;
    let pathInput: HTMLInputElement;
    // text hidden off the path's left edge, faded there to show it
    let pathClipped: boolean = $state(false);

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
    // Narrow screens hide the search box behind an icon; open swaps it in
    // for the path. A query keeps it open, for deep links and back/forward.
    let searchOpen: boolean = $state(false);
    let searching: boolean = $derived(searchOpen || !!query);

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
        // left search, such as by a result link: back to the path. Not while
        // typing, where deleting the last character also returns to a path
        if (!query && document.activeElement !== input) searchOpen = false;
    });

    // flushSync so the box is shown before focus: iOS raises the keyboard
    // only for a focus() made synchronously within the tap
    function openSearch() {
        flushSync(() => searchOpen = true);
        input.focus();
    }

    function closeSearch() {
        searchOpen = false;
        if (query) navigateHash(preSearchHash, true);  // restore directory in place
    }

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
        openSearch();
    }

    // Scroll a long path to its end, where the current directory's name is.
    // Read path and searching so this reruns on navigation and when the path
    // is swapped back in on phones: display: none drops the scroll position
    $effect(() => {
        path; searching;
        pathInput.scrollLeft = pathInput.scrollWidth;
        pathClipped = pathInput.scrollLeft > 0;
    });

    onMount(() => {
        input.focus();
    });
</script>

<svelte:window onkeydown={handleKeydown} />

<div id="astralbrowser-toolbar" class:searching>
    <form id="astralbrowser-toolbar-path" onsubmit={(e) => { e.preventDefault(); handlePathSubmit(e); }}>
        <input type="text" value={query && "Search results" || path} name="path" spellcheck="false" disabled={!!query} bind:this={pathInput} class:clipped={pathClipped} onscroll={() => pathClipped = pathInput.scrollLeft > 0}>
        <input type="submit" hidden />
    </form>
    <button type="button" id="astralbrowser-toolbar-open-search" aria-label="Search" onclick={openSearch}></button>
    <!-- .search is aerogel's search card (static/css/search.css), as
         monitorlizard's. The demo's global.css carries a copy -->
    <form id="astralbrowser-toolbar-search" class="search" onsubmit={(e) => e.preventDefault()}>
        <input type="search" value={query} oninput={handleSearchInput} name="query" placeholder="Search [t]" spellcheck="false" autocomplete="off" bind:this={input} />
        <button type="button" id="astralbrowser-toolbar-close-search" aria-label="Close search" onclick={closeSearch}></button>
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

    /* icon buttons: a glyph masked over currentColor, so it follows the
       text colour, on a 44px tap target. Reset in full, as aerogel styles
       every button and form button as a bevelled CTA */
    :global(#astralbrowser-toolbar-open-search),
    :global(#astralbrowser-toolbar-close-search) {
        display: none;
        flex: none;
        width: 44px;
        height: 44px;
        margin: 0;
        padding: 0;
        border: 0;
        box-shadow: none;
        background: currentColor;
        cursor: pointer;
    }

    :global(#astralbrowser-toolbar-open-search) {
        mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round'%3E%3Ccircle cx='10.5' cy='10.5' r='6.5'/%3E%3Cpath d='M15.5 15.5 21 21'/%3E%3C/svg%3E") center / 24px no-repeat;
    }

    :global(#astralbrowser-toolbar-close-search) {
        /* to the card's edge padding, so the glyph is not inset twice */
        margin-right: -12px;
        mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round'%3E%3Cpath d='M6 6 18 18M18 6 6 18'/%3E%3C/svg%3E") center / 20px no-repeat;
    }

    /* phones: the path with a search icon beside it; tapping the icon swaps
       the path for a full width search box with a close button */
    @media (max-width: 700px) {
        :global(#astralbrowser-toolbar-path) {
            flex: 1;
            min-width: 0;
        }

        :global(#astralbrowser-toolbar-search) {
            width: 100%;
        }

        :global(#astralbrowser-toolbar:not(.searching) #astralbrowser-toolbar-search),
        :global(#astralbrowser-toolbar.searching #astralbrowser-toolbar-path) {
            display: none;
        }

        :global(#astralbrowser-toolbar:not(.searching) #astralbrowser-toolbar-open-search),
        :global(#astralbrowser-toolbar.searching #astralbrowser-toolbar-close-search) {
            display: block;
        }

        /* the close button stands in for it; both showed side by side */
        :global(#astralbrowser-toolbar-search input::-webkit-search-cancel-button) {
            display: none;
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

    /* a mask, not aerogel's bar fade (a gradient in the bar's colour laid
       over the edge): the path sits on #astralbrowser's gradient, which no
       single colour matches */
    :global(#astralbrowser-toolbar form input[name="path"].clipped) {
        mask-image: linear-gradient(to right, transparent, black 40px);
    }
</style>
