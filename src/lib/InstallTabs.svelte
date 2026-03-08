<script lang="ts">
  type Tab = 'cli' | 'prompt' | 'sveltekit' | 'vite';
  let active = $state<Tab>('cli');
  let copied = $state(false);

  const tabs: { id: Tab; label: string; icon: string }[] = [
    { id: 'cli', label: 'CLI', icon: '>_' },
    { id: 'prompt', label: 'Prompt', icon: '↩' },
    { id: 'sveltekit', label: 'SvelteKit', icon: '◆' },
    { id: 'vite', label: 'Vite', icon: '⚡' },
  ];

  const content: Record<Tab, { code: string; lang: string }> = {
    cli: {
      lang: 'bash',
      code: 'npx sveltekit-grab init'
    },
    prompt: {
      lang: 'text',
      code: `Find the SvelteKit project in this workspace (look for package.json with a @sveltejs/kit dependency). If there are multiple, ask me which one. Then run \`npx sveltekit-grab init\` in that project's root directory to install SvelteKit Grab.`
    },
    sveltekit: {
      lang: 'bash',
      code: `# Install
bun add -d sveltekit-grab

# src/routes/+layout.svelte
<script lang="ts">
  import { dev } from '$app/environment'
  import SvelteGrab from 'sveltekit-grab'
<\/script>

{#if dev}
  <SvelteGrab />
{/if}

{@render children?.()}`
    },
    vite: {
      lang: 'ts',
      code: `// main.ts (dev only)
import { init } from 'sveltekit-grab'

if (import.meta.env.DEV) {
  init({ activationKey: 'c' })
}`
    }
  };

  async function copy() {
    try {
      await navigator.clipboard.writeText(content[active].code);
      copied = true;
      setTimeout(() => { copied = false; }, 2000);
    } catch {
      // fallback: select text
    }
  }
</script>

<div class="install-tabs">
  <div class="tab-bar">
    {#each tabs as tab}
      <button
        class="tab-btn"
        class:active={active === tab.id}
        onclick={() => active = tab.id}
      >
        <span class="tab-icon">{tab.icon}</span>
        {tab.label}
      </button>
    {/each}
  </div>

  <div class="code-area">
    <button class="copy-btn" onclick={copy} aria-label="Copy to clipboard">
      {#if copied}
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
          <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
      {:else}
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
          <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
        </svg>
      {/if}
    </button>
    <pre class="code-block"><code>{content[active].code}</code></pre>
  </div>
</div>

<style>
  .install-tabs {
    background: #0d1117;
    border: 1px solid #30363d;
    border-radius: 0;
    overflow: hidden;
    max-width: 560px;
    width: 100%;
  }

  .tab-bar {
    display: flex;
    background: #161b22;
    border-bottom: 1px solid #30363d;
    overflow-x: auto;
  }

  .tab-btn {
    display: flex;
    align-items: center;
    gap: 5px;
    padding: 9px 16px;
    font-size: 13px;
    font-weight: 500;
    color: #6e7681;
    background: transparent;
    border: none;
    border-bottom: 2px solid transparent;
    cursor: pointer;
    white-space: nowrap;
    transition: color 0.15s, border-color 0.15s;
    font-family: inherit;
  }

  .tab-btn:hover {
    color: #e6edf3;
  }

  .tab-btn.active {
    color: #e6edf3;
    border-bottom-color: #2ecc71;
  }

  .tab-icon {
    font-size: 12px;
    opacity: 0.7;
    font-family: ui-monospace, Menlo, monospace;
  }

  .code-area {
    position: relative;
    padding: 16px 18px;
  }

  .code-block {
    font-family: ui-monospace, 'Cascadia Code', Menlo, monospace;
    font-size: 12.5px;
    line-height: 1.7;
    color: #e6edf3;
    white-space: pre-wrap;
    word-break: break-word;
    margin: 0;
    padding-right: 32px;
  }

  .code-block code {
    color: inherit;
  }

  .copy-btn {
    position: absolute;
    top: 12px;
    right: 12px;
    background: #21262d;
    border: 1px solid #30363d;
    border-radius: 0;
    padding: 5px 7px;
    color: #8b949e;
    cursor: pointer;
    transition: color 0.15s, background 0.15s;
    display: flex;
    align-items: center;
  }

  .copy-btn:hover {
    color: #e6edf3;
    background: #30363d;
  }
</style>
