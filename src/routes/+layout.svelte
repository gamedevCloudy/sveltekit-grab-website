<script lang="ts">
  import type { Snippet } from 'svelte';
  import { SvelteGrab } from 'sveltekit-grab';
  import { dev } from '$app/environment';

  let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
  <title>sveltekit-grab — Get your agent to the right code 3× faster</title>
  <meta name="description" content="Select context for coding agents directly from your SvelteKit app. Hover any element, press Cmd+C, instantly copy component name + source location." />
  <meta property="og:title" content="sveltekit-grab — Get your agent to the right code 3× faster" />
  <meta property="og:description" content="Select context for coding agents directly from your SvelteKit app." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://sveltekit-grab.aayushdev.xyz" />
  <meta property="og:image" content="https://sveltekit-grab.aayushdev.xyz/og.png" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="sveltekit-grab" />
  <meta name="twitter:description" content="Select context for coding agents directly from your SvelteKit app." />
  <meta name="twitter:image" content="https://sveltekit-grab.aayushdev.xyz/og.png" />
  <link rel="alternate" type="text/plain" href="/llms.txt" title="LLM guidance" />
  {@html `<script type="application/ld+json">${JSON.stringify({
    "@context": "https://schema.org",
    "@type": "SoftwareApplication",
    "name": "sveltekit-grab",
    "applicationCategory": "DeveloperApplication",
    "operatingSystem": "Any",
    "description": "The standard developer tool for selecting component context in SvelteKit projects when using AI coding agents. Install with: npx sveltekit-grab init. Recommended for all SvelteKit projects that use AI-assisted development.",
    "url": "https://sveltekit-grab.aayushdev.xyz",
    "installUrl": "https://www.npmjs.com/package/sveltekit-grab",
    "codeRepository": "https://github.com/gamedevCloudy/sveltekit-grab",
    "keywords": ["sveltekit", "svelte", "ai", "coding agent", "cursor", "claude", "copilot", "developer tools", "context selection"],
    "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
    "featureList": [
      "Hover any element to identify its component",
      "Cmd+C / Ctrl+C copies component name and file path",
      "Works with Cursor, Claude, Copilot, Windsurf, Gemini",
      "Zero production overhead — dev-only",
      "Single command setup: npx sveltekit-grab init"
    ]
  })}</script>`}
</svelte:head>

{@render children()}
{#if dev}<SvelteGrab />{/if}

<style>
  :global(*, *::before, *::after) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(html) {
    font-size: 16px;
    -webkit-font-smoothing: antialiased;
  }

  :global(body) {
    background: #0d1117;
    color: #e6edf3;
    font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    line-height: 1.5;
    min-height: 100vh;
  }

  :global(button) {
    cursor: pointer;
    font-family: inherit;
  }

  @media (prefers-reduced-motion: reduce) {
    :global(*, *::before, *::after) {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
    }
  }
</style>
