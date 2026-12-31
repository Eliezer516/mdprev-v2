<script>
    import CodeMirror from "svelte-codemirror-editor";
    import { markdown } from "@codemirror/lang-markdown";
    import { oneDark } from "@codemirror/theme-one-dark";
    import MarkdownIt from "markdown-it";
    import mathjax3 from "markdown-it-mathjax3";
    
    let value = $state(localStorage.getItem("code") || "");
    let leftWidth = $state(50);
    let splitEl;
    const md = new MarkdownIt().use(mathjax3);
    const html = $derived(md.render(value));

    function resize(clientX) {
      const rect = splitEl.getBoundingClientRect();
      const pct = ((clientX - rect.left) / rect.width) * 100;
      leftWidth = Math.min(80, Math.max(20, pct));
    }

    function startDrag(e) {
      e.preventDefault();
      const move = (ev) => resize(ev.clientX);
      const up = () => {
        window.removeEventListener("pointermove", move);
        window.removeEventListener("pointerup", up);
      };
      window.addEventListener("pointermove", move);
      window.addEventListener("pointerup", up);
    }

    function onKey(e) {
      if (e.key === "ArrowLeft") leftWidth = Math.max(20, leftWidth - 5);
      if (e.key === "ArrowRight") leftWidth = Math.min(80, leftWidth + 5);
    }
</script>

<main class="split" bind:this={splitEl} style="grid-template-columns: {leftWidth}fr 6px {100 - leftWidth}fr">
  <CodeMirror
    bind:value
    lang={markdown()}
    theme={oneDark}
    lineWrapping
    placeholder="Escribe Markdown aquí…"
    styles={{ "&": { height: "100%" } }}
    onchange={(code) => localStorage.setItem("code", code)}
  />
  <button
    type="button"
    class="divider"
    aria-label="Redimensionar paneles"
    onpointerdown={startDrag}
    onkeydown={onKey}
  ></button>
  <div class="markdown preview markdown-body">{@html html}</div>
</main>

<style>
  main {
    height: 100vh;
  }

  .split {
    display: grid;
  }

  .split > :global(.cm-editor) {
    height: 100%;
    min-width: 0;
  }

  .divider {
    padding: 0;
    border: none;
    cursor: col-resize;
    background: #ddd;
    touch-action: none;
  }

  .divider:hover,
  .divider:focus {
    background: #4F81E5;
    outline: none;
  }

  .preview {
    height: 100%;
    overflow: auto;
    padding: 1rem;
    min-width: 0;
  }
</style>
