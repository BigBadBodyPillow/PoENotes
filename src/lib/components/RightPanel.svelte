<script lang="ts">
  import type { Snippet } from "svelte";

  let { children }: { children: Snippet } = $props();

  let expanded: boolean = $state(true);

  function toggleShow() {
    expanded = !expanded;
  }
</script>

<div class="right-panel" class:collapsed={!expanded}>
  {#if expanded}
    <button class="hide" onclick={toggleShow}>hide</button>
    {@render children()}
  {:else}
    <button class="show" onclick={toggleShow}>expand</button>
  {/if}
</div>

<style>
  .right-panel {
    display: flex;
    flex-direction: column;

    gap: var(--spacing-10);
  }
  :global(.collapsed) {
    justify-content: center;
  }
  :not(.collapsed) {
    &.right-panel {
      background-color: var(--background-but-slightly-different);
    }
  }
  button {
    width: fit-content;

    font-family: var(--font-roboto-mono);
    color: light-dark(
      hsl(from var(--text) h s calc(l + 10)),
      hsl(from var(--text) h s calc(l - 20))
    );
    border: none;

    margin-top: var(--spacing-10);
  }

  .hide {
    text-transform: uppercase;
    background: none;
    padding: 0.2rem 1rem;

    text-underline-offset: 6px;
  }

  .hide:hover,
  :global(.alt-pressed) .hide {
    color: var(--accent);
    text-decoration: underline dashed;
  }

  .show {
    padding: 1.5rem 1rem;
    margin-right: var(--spacing-10);
    background-color: var(--background-but-slightly-different);
    transition:
      background-color 0.15s,
      color 0.15s;
  }

  .show:hover {
    color: var(--text);
    background-color: var(--tile);
  }
</style>
