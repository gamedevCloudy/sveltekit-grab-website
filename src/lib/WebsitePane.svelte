<script lang="ts">
  import type { GrabbedElement } from './types.js';

  let {
    onGrab,
    phase
  }: {
    onGrab: (info: GrabbedElement) => void;
    phase: 'idle' | 'searching' | 'failed' | 'grabbed' | 'found';
  } = $props();

  let hoveredEl = $state<string | null>(null);
  let grabbedEl = $state<string | null>(null);
  let showCopied = $state(false);
  let mouseInPane = $state(false);

  // DOM refs for rect tracking
  let headingRef = $state<HTMLElement | null>(null);
  let nameRef    = $state<HTMLElement | null>(null);
  let emailRef   = $state<HTMLElement | null>(null);
  let submitRef  = $state<HTMLElement | null>(null);

  const refs: Record<string, () => HTMLElement | null> = {
    heading: () => headingRef,
    name:    () => nameRef,
    email:   () => emailRef,
    submit:  () => submitRef,
  };

  let hoveredRect = $state<DOMRect | null>(null);

  // Center of hovered element — crosshairs snap to this
  let cx = $derived(hoveredRect ? hoveredRect.left + hoveredRect.width  / 2 : 0);
  let cy = $derived(hoveredRect ? hoveredRect.top  + hoveredRect.height / 2 : 0);

  function onEnter(key: string) {
    hoveredEl = key;
    hoveredRect = refs[key]()?.getBoundingClientRect() ?? null;
  }

  function onLeave() {
    hoveredEl = null;
    hoveredRect = null;
  }

  const elements: Record<string, GrabbedElement> = {
    heading: {
      name: 'PageHeading',
      tag: 'h2',
      file: 'src/lib/ContactForm.svelte',
      line: 8,
      html: '<h2 class="form-title">Contact Us</h2>'
    },
    name: {
      name: 'TextInput',
      tag: 'input',
      file: 'src/lib/TextInput.svelte',
      line: 15,
      html: '<input type="text" placeholder="Your name" class="input" />'
    },
    email: {
      name: 'TextInput',
      tag: 'input',
      file: 'src/lib/TextInput.svelte',
      line: 15,
      html: '<input type="email" placeholder="you@example.com" class="input" />'
    },
    submit: {
      name: 'SubmitButton',
      tag: 'button',
      file: 'src/lib/SubmitButton.svelte',
      line: 23,
      html: '<button class="btn-primary" type="submit">\n  Submit\n</button>'
    }
  };

  function grab(key: string) {
    if (phase !== 'failed') return;
    grabbedEl = key;
    showCopied = true;
    onGrab(elements[key]);
    setTimeout(() => { showCopied = false; }, 2000);
  }

  $effect(() => {
    if (phase !== 'failed') return;

    function onKey(e: KeyboardEvent) {
      if (!(e.metaKey || e.ctrlKey) || e.key !== 'c') return;
      if (!mouseInPane || !hoveredEl) return;
      e.preventDefault();
      grab(hoveredEl);
    }

    window.addEventListener('keydown', onKey, { capture: true });
    return () => window.removeEventListener('keydown', onKey, { capture: true });
  });
</script>

<div class="website-pane" onmouseenter={() => mouseInPane = true} onmouseleave={() => { mouseInPane = false; onLeave(); }}>
  <!-- Browser chrome -->
  <div class="browser-chrome">
    <div class="browser-dots">
      <span class="b-dot"></span>
      <span class="b-dot"></span>
      <span class="b-dot"></span>
    </div>
    <div class="url-bar">
      <svg width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" class="lock-icon">
        <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
        <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
      </svg>
      localhost:5173
    </div>
    <div class="browser-actions"></div>
  </div>

  <!-- Page content -->
  <div class="page-content">
    <div class="card">
      <!-- Heading -->
      <div
        class="grabbable heading-el"
        class:grabbed-el={grabbedEl === 'heading'}
        bind:this={headingRef}
        onmouseenter={() => onEnter('heading')}
        onmouseleave={onLeave}
      >
        <h2>Contact Us</h2>
      </div>

      <form onsubmit={(e) => e.preventDefault()}>
        <!-- Name input -->
        <div
          class="field-wrapper grabbable"
          class:grabbed-el={grabbedEl === 'name'}
          bind:this={nameRef}
          onmouseenter={() => onEnter('name')}
          onmouseleave={onLeave}
        >
          <label for="name-input">Name</label>
          <input id="name-input" type="text" placeholder="Your name" />
        </div>

        <!-- Email input -->
        <div
          class="field-wrapper grabbable"
          class:grabbed-el={grabbedEl === 'email'}
          bind:this={emailRef}
          onmouseenter={() => onEnter('email')}
          onmouseleave={onLeave}
        >
          <label for="email-input">Email</label>
          <input id="email-input" type="email" placeholder="you@example.com" />
        </div>

        <!-- Submit button -->
        <div
          class="submit-wrapper grabbable"
          class:grabbed-el={grabbedEl === 'submit'}
          bind:this={submitRef}
          onmouseenter={() => onEnter('submit')}
          onmouseleave={onLeave}
        >
          <button type="submit" class="submit-btn">Submit</button>
        </div>
      </form>
    </div>

    <!-- Copied toast -->
    {#if showCopied}
      <div class="toast">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#2ecc71" stroke-width="2.5">
          <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
        Copied to clipboard
      </div>
    {/if}
  </div>

  <!-- Lib overlay: only during failed phase when hovering -->
  {#if phase === 'failed' && hoveredRect}
    <!-- Highlight fill -->
    <div class="sg-highlight" style="top:{hoveredRect.top}px;left:{hoveredRect.left}px;width:{hoveredRect.width}px;height:{hoveredRect.height}px"></div>

    <!-- Crosshairs (snap to element center) -->
    <div class="sg-cross sg-cross-h" style="top:{cy}px"></div>
    <div class="sg-cross sg-cross-v" style="left:{cx}px"></div>

    <!-- Corner brackets -->
    <div class="sg-corner sg-corner-tl" style="top:{hoveredRect.top}px;left:{hoveredRect.left}px"></div>
    <div class="sg-corner sg-corner-tr" style="top:{hoveredRect.top}px;left:{hoveredRect.right}px"></div>
    <div class="sg-corner sg-corner-bl" style="top:{hoveredRect.bottom}px;left:{hoveredRect.left}px"></div>
    <div class="sg-corner sg-corner-br" style="top:{hoveredRect.bottom}px;left:{hoveredRect.right}px"></div>

    <!-- Dimension badge (centered below element) -->
    <div class="sg-dim" style="top:{hoveredRect.bottom + 6}px;left:{cx}px;transform:translateX(-50%)">
      {Math.round(hoveredRect.width)} × {Math.round(hoveredRect.height)}
    </div>

    <!-- Label pill (above element) -->
    <div class="sg-label" style="top:{Math.max(hoveredRect.top - 30, 4)}px;left:{hoveredRect.left}px">
      {#if hoveredEl}
        <span class="sg-label-tag">{elements[hoveredEl].tag}</span>
        <span class="sg-label-sep">·</span>
        <span class="sg-label-component">{elements[hoveredEl].name}</span>
        <span class="sg-label-sep">@</span>
        <span class="sg-label-file">{elements[hoveredEl].file}:{elements[hoveredEl].line}</span>
      {/if}
    </div>
  {/if}
</div>

<style>
  .website-pane {
    background: #161b22;
    border: 1px solid #30363d;
    border-radius: 0;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    height: 100%;
    min-height: 420px;
  }

  .browser-chrome {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 14px;
    background: #1c2128;
    border-bottom: 1px solid #30363d;
  }

  .browser-dots {
    display: flex;
    gap: 5px;
  }

  .b-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #30363d;
  }

  .url-bar {
    flex: 1;
    text-align: center;
    font-size: 12px;
    font-family: ui-monospace, Menlo, monospace;
    color: #6e7681;
    background: #0d1117;
    border: 1px solid #30363d;
    border-radius: 6px;
    padding: 3px 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    max-width: 200px;
    margin: 0 auto;
  }

  .lock-icon {
    color: #6e7681;
    flex-shrink: 0;
  }

  .browser-actions {
    width: 60px;
  }

  .page-content {
    flex: 1;
    padding: 24px 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
  }

  .card {
    background: #0d1117;
    border: 1px solid #21262d;
    border-radius: 10px;
    padding: 24px 28px;
    width: 100%;
    max-width: 320px;
  }

  /* Grabbable wrapper */
  .grabbable {
    position: relative;
    border-radius: 6px;
    cursor: default;
    background: transparent;
    border: none;
    text-align: left;
    width: 100%;
    padding: 0;
  }

  .grabbable.grabbed-el {
    outline: 2px solid #2ecc71;
    background: rgba(46, 204, 113, 0.06);
    animation: grabFlash 0.5s ease;
  }

  .heading-el {
    display: block;
    margin-bottom: 16px;
  }

  .heading-el h2 {
    font-size: 18px;
    font-weight: 700;
    color: #e6edf3;
    padding: 4px 2px;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .field-wrapper {
    display: flex;
    flex-direction: column;
    gap: 5px;
    padding: 4px 4px 4px;
  }

  label {
    font-size: 12px;
    font-weight: 500;
    color: #8b949e;
  }

  input {
    padding: 8px 10px;
    background: #161b22;
    border: 1px solid #30363d;
    border-radius: 6px;
    color: #e6edf3;
    font-size: 13px;
    font-family: inherit;
    outline: none;
    width: 100%;
    pointer-events: none;
  }

  .submit-wrapper {
    padding: 4px;
    margin-top: 4px;
  }

  .submit-btn {
    width: 100%;
    padding: 9px 16px;
    background: #2ecc71;
    color: #0d1117;
    border: none;
    border-radius: 6px;
    font-size: 14px;
    font-weight: 600;
    cursor: inherit;
    pointer-events: none;
    transition: opacity 0.15s;
  }

  .toast {
    position: absolute;
    bottom: 16px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    align-items: center;
    gap: 6px;
    background: #1c2a1e;
    border: 1px solid rgba(46, 204, 113, 0.3);
    border-radius: 20px;
    padding: 6px 14px;
    font-size: 12.5px;
    color: #2ecc71;
    white-space: nowrap;
    animation: fadeSlideUp 0.25s ease;
  }

  /* ── Lib overlay styles (sg-*) ── */
  .sg-highlight {
    position: fixed; box-sizing: border-box;
    background: rgba(46,204,113,0.06); border: 1px solid rgba(46,204,113,0.3);
    pointer-events: none; z-index: 999998;
  }
  .sg-cross { position: fixed; background: rgba(46,204,113,0.2); pointer-events: none; z-index: 999997; }
  .sg-cross-h { left:0; width:100vw; height:1px; transform:translateY(-50%); }
  .sg-cross-v { top:0; width:1px; height:100vh; transform:translateX(-50%); }
  .sg-corner { position:fixed; width:8px; height:8px; pointer-events:none; z-index:999999; }
  .sg-corner-tl { border-top:2px solid #2ecc71; border-left:2px solid #2ecc71; transform:translate(-1px,-1px); }
  .sg-corner-tr { border-top:2px solid #2ecc71; border-right:2px solid #2ecc71; transform:translate(-7px,-1px); }
  .sg-corner-bl { border-bottom:2px solid #2ecc71; border-left:2px solid #2ecc71; transform:translate(-1px,-7px); }
  .sg-corner-br { border-bottom:2px solid #2ecc71; border-right:2px solid #2ecc71; transform:translate(-7px,-7px); }
  .sg-dim {
    position:fixed; background:#0d1117; border:1px solid #2ecc71; color:#2ecc71;
    font-family:ui-monospace,Menlo,monospace; font-size:10px; font-weight:500;
    padding:2px 7px; border-radius:4px; white-space:nowrap; pointer-events:none; z-index:999999;
  }
  .sg-label {
    position:fixed; background:#0d1117; border:1px solid #30363d;
    font-family:ui-monospace,Menlo,monospace; font-size:11px; line-height:1;
    padding:5px 9px; border-radius:5px; white-space:nowrap; pointer-events:none;
    z-index:999999; display:flex; align-items:center; gap:5px;
    box-shadow:0 2px 10px rgba(0,0,0,0.5);
  }
  .sg-label-tag { color:#2ecc71; }
  .sg-label-sep { color:#484f58; }
  .sg-label-component { color:#e6edf3; }
  .sg-label-file { color:#8b949e; }

  @keyframes fadeSlideUp {
    from { opacity: 0; transform: translateX(-50%) translateY(8px); }
    to   { opacity: 1; transform: translateX(-50%) translateY(0); }
  }

  @keyframes grabFlash {
    0%   { background: rgba(46, 204, 113, 0.25); }
    100% { background: rgba(46, 204, 113, 0.06); }
  }
</style>
