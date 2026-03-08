<script lang="ts">
  import type { GrabbedElement } from './types.js';

  let {
    phase,
    grabbed
  }: {
    phase: 'idle' | 'searching' | 'failed' | 'grabbed' | 'found';
    grabbed: GrabbedElement | null;
  } = $props();

  // Which lines are visible
  let visibleLines = $state(0);

  const searchLines = [
    { type: 'muted', text: 'Explored 3 searches' },
    { type: 'indent', text: 'Grepped submit → ', suffix: 'no matches', suffixClass: 'dim' },
    { type: 'indent', text: 'Grepped button → ', suffix: 'no matches', suffixClass: 'dim' },
    { type: 'indent', text: 'Grepped type="submit" → ', suffix: 'no matches', suffixClass: 'dim' },
  ];

  $effect(() => {
    if (phase === 'searching') {
      visibleLines = 0;
      const timers: ReturnType<typeof setTimeout>[] = [];
      for (let i = 0; i < searchLines.length; i++) {
        timers.push(setTimeout(() => { visibleLines = i + 1; }, 75 + i * 150));
      }
      return () => timers.forEach(clearTimeout);
    }
  });
</script>

<div class="cli-pane">
  <!-- Window chrome -->
  <div class="window-chrome">
    <div class="dots">
      <span class="dot red"></span>
      <span class="dot yellow"></span>
      <span class="dot green"></span>
    </div>
    <span class="window-title">claude</span>
  </div>

  <div class="terminal-body">
    <!-- User message -->
    <div class="user-bubble">
      Can you make the submit button bigger?
    </div>

    {#if phase !== 'idle'}
      <!-- Agent thinking -->
      <div class="agent-line thinking">
        <span class="dot-pulse"></span>
        <span class="muted">Thought for 1s</span>
      </div>
      <div class="agent-line">Let me search for the submit button in your codebase.</div>

      <!-- Search lines -->
      {#each searchLines.slice(0, visibleLines) as line, i}
        {#if line.type === 'muted'}
          <div class="agent-line muted search-header" style="animation-delay: {i * 50}ms">{line.text}</div>
        {:else}
          <div class="agent-line indent" style="animation-delay: {i * 50}ms">
            {line.text}<span class="no-match">{line.suffix}</span>
          </div>
        {/if}
      {/each}
    {/if}

    {#if phase === 'failed' || phase === 'grabbed' || phase === 'found'}
      <div class="error-line">
        <span class="warn-icon">⚠</span>
        I couldn't find what you're looking for :(
      </div>
    {/if}

    {#if phase === 'failed'}
      <div class="grab-prompt">
        <span class="grab-prompt-icon">◆</span>
        <span>
          Try it — hover any element on the right,
          then hold <kbd>⌘C</kbd>
        </span>
      </div>
    {/if}

    {#if phase === 'grabbed' || phase === 'found'}
      <div class="divider">
        <span>grabbed</span>
      </div>

      <div class="user-bubble grab-bubble">
        Here's the element
        {#if grabbed}
          <code class="tag-chip">&lt;{grabbed.tag}&gt;</code>
        {/if}
      </div>
    {/if}

    {#if phase === 'found' && grabbed}
      <div class="agent-line found-anim">
        I found <span class="highlight">{grabbed.name}</span> at
        <code class="file-chip">{grabbed.file}</code> line <span class="highlight">{grabbed.line}</span>.
        Let me take a closer look.
      </div>
      <div class="agent-line tool-call found-anim" style="animation-delay: 300ms">
        Read <code>{grabbed.file.split('/').pop()}</code>
      </div>
      <div class="agent-line found-anim" style="animation-delay: 600ms">
        Found it. Let me resize it for you.
      </div>
    {/if}

    <!-- Cursor blink -->
    {#if phase !== 'idle'}
      <div class="cursor-line">
        <span class="cursor">▋</span>
      </div>
    {/if}
  </div>
</div>

<style>
  .cli-pane {
    background: #0d1117;
    border: 1px solid #30363d;
    border-radius: 0;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    height: 100%;
    min-height: 420px;
  }

  .window-chrome {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 12px 16px;
    background: #161b22;
    border-bottom: 1px solid #30363d;
  }

  .dots {
    display: flex;
    gap: 6px;
  }

  .dot {
    width: 12px;
    height: 12px;
    border-radius: 50%;
  }

  .dot.red    { background: #ff5f57; }
  .dot.yellow { background: #febc2e; }
  .dot.green  { background: #28c840; }

  .window-title {
    font-size: 12px;
    color: #6e7681;
    font-family: ui-monospace, Menlo, monospace;
    margin-left: auto;
    margin-right: auto;
    padding-right: 60px; /* optical center */
  }

  .terminal-body {
    padding: 20px 20px 16px;
    display: flex;
    flex-direction: column;
    gap: 6px;
    flex: 1;
    overflow-y: auto;
  }

  .user-bubble {
    align-self: flex-end;
    background: #2ecc71;
    color: #0d1117;
    padding: 8px 14px;
    border-radius: 18px 18px 4px 18px;
    font-size: 13.5px;
    font-weight: 500;
    max-width: 80%;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .grab-bubble {
    background: #1c2a1e;
    color: #e6edf3;
    border: 1px solid #2ecc71;
    border-radius: 18px 18px 4px 18px;
    animation: fadeSlideIn 0.3s ease;
  }

  .agent-line {
    font-size: 13.5px;
    color: #e6edf3;
    line-height: 1.6;
    animation: fadeIn 0.2s ease;
  }

  .agent-line.muted,
  .muted {
    color: #6e7681;
    font-size: 12.5px;
  }

  .agent-line.indent {
    padding-left: 16px;
    font-size: 12.5px;
    color: #8b949e;
  }

  .no-match {
    color: #6e7681;
    font-style: italic;
  }

  .agent-line.thinking {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-bottom: 2px;
  }

  .search-header {
    margin-top: 6px;
  }

  .error-line {
    display: flex;
    align-items: center;
    gap: 8px;
    color: #f85149;
    font-size: 13.5px;
    margin-top: 4px;
    animation: fadeIn 0.3s ease;
  }

  .warn-icon {
    font-size: 14px;
  }

  .tool-call {
    background: #161b22;
    border: 1px solid #30363d;
    border-radius: 6px;
    padding: 4px 10px;
    font-size: 12px;
    color: #8b949e;
    width: fit-content;
  }

  .tool-call code {
    color: #79c0ff;
    font-family: ui-monospace, Menlo, monospace;
  }

  .tag-chip {
    font-family: ui-monospace, Menlo, monospace;
    font-size: 12px;
    background: rgba(46, 204, 113, 0.15);
    color: #2ecc71;
    padding: 1px 6px;
    border-radius: 4px;
  }

  .file-chip {
    font-family: ui-monospace, Menlo, monospace;
    font-size: 12px;
    background: #161b22;
    color: #79c0ff;
    padding: 1px 6px;
    border-radius: 4px;
  }

  .highlight {
    color: #2ecc71;
    font-weight: 500;
  }

  .divider {
    display: flex;
    align-items: center;
    gap: 8px;
    margin: 8px 0;
    color: #30363d;
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #6e7681;
  }

  .divider::before,
  .divider::after {
    content: '';
    flex: 1;
    height: 1px;
    background: #21262d;
  }

  .grab-prompt {
    display: flex;
    align-items: flex-start;
    gap: 8px;
    margin-top: 8px;
    padding: 8px 12px;
    background: #0d1117;
    border-left: 2px solid #2ecc71;
    border-radius: 0 4px 4px 0;
    font-size: 12.5px;
    font-family: ui-monospace, Menlo, monospace;
    color: #8b949e;
    line-height: 1.5;
    animation: fadeSlideIn 0.3s ease both;
    animation-delay: 150ms;
  }

  .grab-prompt-icon {
    color: #2ecc71;
    font-size: 10px;
    margin-top: 2px;
    flex-shrink: 0;
  }

  .grab-prompt kbd {
    display: inline-block;
    background: #161b22;
    border: 1px solid #30363d;
    border-radius: 4px;
    padding: 1px 5px;
    font-size: 11px;
    font-family: ui-monospace, Menlo, monospace;
    color: #e6edf3;
  }

  .found-anim {
    animation: fadeSlideIn 0.35s ease both;
  }

  .cursor-line {
    margin-top: 4px;
  }

  .cursor {
    color: #2ecc71;
    animation: blink 1s step-end infinite;
    font-size: 14px;
  }

  .dot-pulse {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #6e7681;
    display: inline-block;
    animation: pulse 1.5s ease-in-out infinite;
  }

  @keyframes fadeIn {
    from { opacity: 0; }
    to   { opacity: 1; }
  }

  @keyframes fadeSlideIn {
    from { opacity: 0; transform: translateY(6px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @keyframes blink {
    0%, 100% { opacity: 1; }
    50%       { opacity: 0; }
  }

  @keyframes pulse {
    0%, 100% { opacity: 0.4; transform: scale(1); }
    50%       { opacity: 1;   transform: scale(1.3); }
  }
</style>
