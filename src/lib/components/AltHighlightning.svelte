<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    children: Snippet;
    class?: string;
  };

  let { children, class: className = "" }: Props = $props();

  let altPressed = $state(false);

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === "Alt") {
      event.preventDefault();
      altPressed = true;
    }
  }

  function handleKeyup(event: KeyboardEvent) {
    if (event.key === "Alt") {
      event.preventDefault();
      altPressed = false;
    }
  }

  function handleBlur() {
    altPressed = false;
  }
</script>

<svelte:window onkeydown={handleKeydown} onkeyup={handleKeyup} onblur={handleBlur} />

<div class:alt-pressed={altPressed} class={className}>
  {@render children()}
</div>

<style>
  :global(a) {
    text-underline-offset: 6px;
  }

  :global(a:hover),
  :global(.alt-pressed a) {
    text-decoration: underline dashed;
  }
</style>
