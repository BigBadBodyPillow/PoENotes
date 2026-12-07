<script>
  import Character from "./Character.svelte";
</script>

<div class="character-list">
  <ul>
    {#each { length: 15 }}
      <Character name="Name" level={99} ascendancy="Chieftain" league="Standard" />
    {/each}
  </ul>

  <div class="button-group">
    <button>login</button>
  </div>
</div>

<style>
  .character-list {
    /* 
    poe character list takes up ~ 888px of my 2560px screen so :
    888 / 2560 = 
     */
    width: max(800px, 34.6875vw);
    height: 100%;
    display: flex;
    flex-direction: column;

    background-color: light-dark(
      hsl(from var(--background) h s calc(l - 8)),
      hsl(from var(--background) h s calc(l + 2))
    );
    padding: 1rem;
  }

  ul {
    display: flex;
    flex-direction: column;
    gap: 2rem;

    max-height: 90vh;

    overflow-y: auto;
  }

  .button-group {
    flex: 1;
  }

  @media (max-width: 800px) {
    .character-list {
      width: 100%;
    }
  }
</style>
