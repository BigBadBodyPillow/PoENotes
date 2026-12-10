<script>
  import Character from "./Character.svelte";
</script>

<div class="character-list">
  <ul>
    {#each { length: 15 }}
      <Character name="Name" level={99} ascendancy="Chieftain" league="Standard" />
    {/each}
  </ul>
</div>

<style>
  .character-list {
    /* 
    poe character list takes up ~ 888px of my 2560px screen so :
    888 / 2560 = 
     */
    width: max(700px, 34.6875vw);
    min-height: 0;
    display: flex;
    flex-direction: column;

    padding: 1rem;
  }

  ul {
    display: flex;
    flex-direction: column;
    gap: 2rem;

    overflow-y: auto;
    scrollbar-width: thin;
  }

  @media (max-width: 800px) {
    .character-list {
      width: 100%;
    }
  }
</style>
