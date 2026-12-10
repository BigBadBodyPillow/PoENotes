<script>
  import AltHighlightning from "#lib/components/AltHighlightning.svelte";
  import CharacterInventory from "#lib/components/CharacterInventory/CharacterInventory.svelte";
  import CharacterList from "#lib/components/CharacterList/CharacterList.svelte";
  import RightPanel from "#lib/components/RightPanel.svelte";
</script>

<AltHighlightning class="ff">
  <CharacterInventory />

  <RightPanel>
    <CharacterList />
  </RightPanel>
</AltHighlightning>

<style>
  :root {
    --font-20: 2rem;
    --font-22: 2.2rem;
    --background-but-slightly-different: light-dark(
      hsl(from var(--background) h s calc(l - 8)),
      hsl(from var(--background) h s calc(l + 2))
    );
    --tile: light-dark(
      hsl(from var(--background) h s calc(l - 15)),
      hsl(from var(--background) h s calc(l + 10))
    );
  }

  :global(body) {
    /* display: flex;
    justify-content: flex-end; */
    font-variant: small-caps;
    font-family: var(--font-space-grotesk);
  }
  :global(.ff) {
    display: flex;
    justify-content: space-between;
    height: 100%;
  }

  :global(button) {
    cursor: pointer;
  }
</style>
