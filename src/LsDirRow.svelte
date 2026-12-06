<script lang="ts">
    import { humanFileSize, humanRelativeTime, joinPath } from './util';

    let { item, mountPoint, path = "/", selected = false, audioPlaying = false, onAudioPlay, onAudioStop }: {
        item: ListingItem;
        mountPoint: string;
        path?: string;
        selected?: boolean;
        audioPlaying?: boolean;
        onAudioPlay?: () => void;
        onAudioStop?: () => void;
    } = $props();

    let tr: HTMLTableRowElement;

    $effect(() => {
        if (selected) {
            tr.scrollIntoView({block: "nearest"});
        }
    });
</script>
<tr class:selected bind:this={tr}>
    {#if item.type == "directory"}
        <td class="name"><a class="astralbrowser-directory" href={'#' + joinPath(path, item.name, "/")}>{joinPath(item.name, "/")}</a></td>
        <td class="size"></td>
        <td class="mtime">{humanRelativeTime(item.mtime)}</td>
    {:else if item.type == "file"}
        <td class="name">
            <a href={joinPath(mountPoint, path, item.name)}>{item.name}</a>
            {#if onAudioPlay}
                <button class="audio-play-btn" class:playing={audioPlaying} aria-label={audioPlaying ? "Stop" : "Play"} onclick={() => audioPlaying ? onAudioStop?.() : onAudioPlay?.()}>
                    {#if audioPlaying}
                        <svg class="audio-icon" viewBox="0 0 16 16"><rect x="3" y="3" width="10" height="10" rx="1" /></svg>
                    {:else}
                        <svg class="audio-icon" viewBox="0 0 16 16"><path d="M4 2.5v11l9-5.5z" /></svg>
                    {/if}
                </button>
            {/if}
        </td>
        <td class="size">{humanFileSize(item.size)}</td>
        <td class="mtime">{humanRelativeTime(item.mtime)}</td>
    {/if}
</tr>

<style>
    /* The play/stop button is taller than a text line, so audio rows would be
       taller than plain rows. Give every row the button's box height (1em icon
       + 2*4px padding + 2*1px border) so all rows match and their text centres
       (vertical-align:middle) regardless of whether a button is present. */
    td {
        line-height: 28px;
    }

    /* floated right; equal padding -> square */
    .audio-play-btn {
        float: right;
        font-size: 18px;
        padding: 4px;
        margin: 0;
        /* Match the host theme's CTA buttons (aerogel): pull colours from its
           CSS vars when embedded in the portal, falling back to the standalone
           colours. No rounded border. currentColor drives the icon fill. */
        border: 1px solid var(--text, black);
        background: var(--bg, lightgray);
        color: var(--text, inherit);
        cursor: pointer;
        visibility: hidden;
        line-height: 0;
    }

    /* icon scales with the button's font-size (see the mobile override below).
       Both icons share the same 1em square box so play/stop never shift layout. */
    .audio-icon {
        width: 1em;
        height: 1em;
        fill: currentColor;
        display: block;
    }

    tr:hover .audio-play-btn,
    tr.selected .audio-play-btn,
    .audio-play-btn.playing {
        visibility: visible;
    }

    /* Phones: each row reflows into a two-line block, as monitorlizard's
       ReportTable. Name on top, age and size under it in muted text. No
       backgrounds or margins of its own: the host's (aerogel's) row stripes
       and selected outline carry over, as the tr stays a tr. */
    @media (max-width: 700px) {
        tr {
            display: grid;
            grid-template-columns: minmax(0, 1fr) auto;
            grid-template-areas:
                'name name'
                'mtime size';
            gap: 2px 8px;
            padding: 10px;
        }

        td {
            padding: 0;
            line-height: normal;
        }

        /* bigger icon -> taller button; name line keeps the button's height
           whether or not one is present */
        .name {
            grid-area: name;
            line-height: 32px;
            overflow-wrap: anywhere;
        }

        .mtime,
        .size {
            font-size: 13px;
            color: var(--text-muted, #555);
        }

        .mtime {
            grid-area: mtime;
        }

        .size {
            grid-area: size;
            text-align: right;
        }

        /* no hover on touch; show permanently */
        .audio-play-btn {
            visibility: visible;
            font-size: 22px;
        }
    }
</style>
