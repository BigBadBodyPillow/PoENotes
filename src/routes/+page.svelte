<script>
  import AltHighlightning from "#lib/components/AltHighlightning.svelte";
  import CharacterList from "#lib/components/CharacterList/CharacterList.svelte";
</script>

<AltHighlightning class="ff">
  <CharacterList />
</AltHighlightning>

<style>
  :root {
    --font-20: 2rem;
    --font-22: 2.2rem;
  }

  :global(body) {
    /* display: flex;
    justify-content: flex-end; */
    font-variant: small-caps;
    font-family: var(--font-space-grotesk);
  }
  :global(.ff) {
    display: flex;
    justify-content: flex-end;
    height: 100%;
  }
</style>
