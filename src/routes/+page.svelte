<script lang="ts">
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

<div class:alt-pressed={altPressed}>
  <h1>Welcome to SvelteKit</h1>
  <p>
    Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation
  </p>
</div>

<style>
  a {
    text-underline-offset: 6px;
  }

  a:hover,
  .alt-pressed a {
    text-decoration: underline dashed;
  }
</style>
