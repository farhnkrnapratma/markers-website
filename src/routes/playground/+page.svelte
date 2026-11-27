<!--
SPDX-FileCopyrightText: 2026 Farhan Kurnia Pratama

SPDX-License-Identifier: MIT OR Apache-2.0
-->

<script lang="ts">
    import PlaygroundShell from '@farhnkrnapratma/docs-ui/layout/PlaygroundShell.svelte';
    import CodeEditor from '@mdrs/editor/CodeEditor.svelte';
    import { onMount } from 'svelte';
    import Brand from '#lib/Brand.svelte';
    import {
        type ConversionOptions,
        defaultSettings,
        encodeSource,
        runConvert,
        type Settings,
        sharedSource
    } from '#lib/playground.ts';
    import { pageTitle, siteName, siteUrl } from '#lib/site.ts';
    import example from '../../../content/playground.html?raw';

    type Engine = { convert: (html: string, options: ConversionOptions) => string };

    let engine = $state<Engine>();
    let loadError = $state('');
    let code = $state(example.trimEnd());
    let settings = $state<Settings>({ ...defaultSettings });
    let markdown = $state('');
    let summary = $state('');
    let failure = $state('');
    let notice = $state('');

    onMount(() => {
        try {
            code = sharedSource(location.hash) ?? code;
        } catch {
            notice = 'The shared link could not be read.';
        }
        import('@farhnkrnapratma/markers/lazy')
            .then(async lib => {
                await lib.load();
                engine = lib as unknown as Engine;
            })
            .catch((error: unknown) => {
                loadError = error instanceof Error ? error.message : String(error);
            });
    });

    $effect(() => {
        const lib = engine;
        if (!lib) return;
        const html = code;
        const current = { ...settings };
        const timer = setTimeout(() => {
            const outcome = runConvert(lib.convert, html, current);
            if (outcome.ok) {
                markdown = outcome.markdown;
                summary = outcome.summary;
                failure = '';
            } else {
                failure = outcome.message;
            }
            history.replaceState(history.state, '', `#code=${encodeSource(html)}`);
        }, 120);
        return () => clearTimeout(timer);
    });

    function flash(text: string) {
        notice = text;
        setTimeout(() => (notice = ''), 1500);
    }

    async function copy(text: string, done: string) {
        try {
            await navigator.clipboard.writeText(text);
            flash(done);
        } catch {
            flash('Copying is not allowed here.');
        }
    }

    const field = 'rounded-md border border-line bg-surface px-2 py-1';
    const button =
        'rounded-md border border-line px-2 py-1 hover:bg-surface-subtle disabled:cursor-not-allowed disabled:opacity-50';
</script>

<svelte:head>
    <title>{pageTitle('Playground')}</title>
    <meta
        name="description"
        content="Convert HTML to clean Markdown in the browser with Markers." />
    <link
        rel="canonical"
        href="{siteUrl}/playground" />
</svelte:head>

<PlaygroundShell
    sourceLabel="HTML"
    outputLabel="Markdown"
    storageKey="markers-playground-split">
    {#snippet header()}
        <a
            href="/"
            aria-label="{siteName} home"
            class="flex shrink-0 items-center"><Brand size="1.4em" /></a>
        <h1 class="sr-only">{siteName} playground</h1>
        <div class="flex flex-wrap items-center gap-3 text-sm">
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Headings</span>
                <select
                    bind:value={settings.headingStyle}
                    class={field}>
                    <option value="atx">ATX (#)</option>
                    <option value="setext">Setext</option>
                </select>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Links</span>
                <select
                    bind:value={settings.linkStyle}
                    class={field}>
                    <option value="inline">Inline</option>
                    <option value="referenced">Referenced</option>
                </select>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Fence</span>
                <select
                    bind:value={settings.codeFence}
                    class={field}>
                    <option value="`">```</option>
                    <option value="~">~~~</option>
                </select>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Bullet</span>
                <select
                    bind:value={settings.bulletMarker}
                    class={field}>
                    <option value="-">-</option>
                    <option value="*">*</option>
                    <option value="+">+</option>
                </select>
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Base URL</span>
                <input
                    type="url"
                    placeholder="https://example.com/"
                    bind:value={settings.baseUrl}
                    class="{field} w-44" />
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Exclude</span>
                <input
                    type="text"
                    placeholder="footer, .ads"
                    aria-describedby="selector-hint"
                    bind:value={settings.excludeSelectors}
                    class="{field} w-32" />
            </label>
            <label class="flex items-center gap-1.5">
                <span class="text-fg-muted">Include</span>
                <input
                    type="text"
                    placeholder="nav"
                    aria-describedby="selector-hint"
                    bind:value={settings.includeSelectors}
                    class="{field} w-24" />
            </label>
            <span
                id="selector-hint"
                class="sr-only">Comma-separated CSS selectors</span>
        </div>
        <div class="ml-auto flex gap-2 text-sm">
            <button
                type="button"
                onclick={() => copy(markdown, 'Markdown copied')}
                disabled={!markdown}
                class={button}>Copy Markdown</button>
            <button
                type="button"
                onclick={() => copy(location.href, 'Link copied')}
                class={button}>Copy link</button>
        </div>
    {/snippet}
    {#snippet source()}
        <CodeEditor
            bind:value={code}
            language="xml"
            label="HTML source" />
    {/snippet}
    {#snippet output()}
        <CodeEditor
            value={markdown}
            language="mdrs"
            label="Markdown output"
            readonly
            wrap />
    {/snippet}
    {#snippet status()}
        <p class="truncate">
            {notice || (engine ? summary : loadError || 'Loading the converter…')}
        </p>
        {#if failure}
            <p class="text-fg-danger">{failure}</p>
        {/if}
    {/snippet}
</PlaygroundShell>
