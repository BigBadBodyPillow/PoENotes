<script>
  import Character from "./Character.svelte";
</script>

<div class="character-list">
  <ul>
    <Character name="Name" level={99} ascendancy="Chieftain" league="Standard" />
  </ul>
</div>

<style>
  .character-list {
    /* 
    poe character list takes up ~ 888px of my 2560px screen so :
    888 / 2560 = 
     */
    width: max(888px, 34.6875vw);
    height: 100%;
    aspect-ratio: 1;

    background-color: rgb(41, 41, 41);
    padding: 1rem;
  }

  @media (max-width: 800px) {
    .character-list {
      width: 100%;
    }
  }
</style>
