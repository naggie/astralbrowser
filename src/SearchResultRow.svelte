<script lang="ts">
    import { joinPath, splitName, humanFileSize } from './util';
    import { untrack } from 'svelte';

    let { result, mountPoint, selected = false }: {
        result: Result;
        mountPoint: string;
        selected?: boolean;
    } = $props();

    let tr: HTMLTableRowElement;

    // result is fixed per row; untrack avoids a spurious reactivity warning
    const [path, name] = untrack(() => splitName(result.path));

    $effect(() => {
        if (selected) {
            tr.scrollIntoView({block: "nearest"});
        }
    });
</script>
    <tr class:selected bind:this={tr}>
        {#if name.endsWith("/")}
            <td class="name"><a class="astralbrowser-directory" href={'#' + path + name}>{name}</a></td>
            <td class="path"><a href={'#' + path}>{path}</a></td>
        {:else}
            <td class="name"><a href={joinPath(mountPoint, path, name)}>{name}</a></td>
            <td class="path"><a href={'#' + path}>{path}</a></td>
        {/if}
        <td class="size">
            {#if result.size }
                {humanFileSize(result.size)}
            {:else}
                -
            {/if}
        </td>
    </tr>
<style>
    .path a {
        opacity: 0.8;
    }

    /* Phones: name and size on top, the containing path under them in muted
       text. See LsDirRow for why there is no card styling. */
    @media (max-width: 700px) {
        tr {
            display: grid;
            grid-template-columns: minmax(0, 1fr) auto;
            grid-template-areas:
                'name size'
                'path path';
            gap: 2px 8px;
            padding: 10px;
        }

        td {
            padding: 0;
            overflow-wrap: anywhere;
        }

        .name {
            grid-area: name;
        }

        .path {
            grid-area: path;
            font-size: 13px;
        }

        .path a {
            opacity: 1;
            color: var(--text-muted, #555);
        }

        .size {
            grid-area: size;
            text-align: right;
            font-size: 13px;
            color: var(--text-muted, #555);
        }
    }
</style>
