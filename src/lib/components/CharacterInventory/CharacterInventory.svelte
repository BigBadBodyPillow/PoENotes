<div class="character-inventory">
  <div class="gear">
    <div class="helmet">helmet</div>
    <div class="chest">chest</div>
    <div class="gloves">gloves</div>
    <div class="boots">boots</div>
    <div class="belt">belt</div>
    <div class="amulet">amulet</div>
    <div class="ring ring1">ring1</div>
    <div class="ring ring2">ring2</div>
    <div class="weapon weapon1">weapon1</div>
    <div class="weapon weapon2">weapon2</div>
  </div>
  <div class="flasks-and-charms">
    <div class="life flask">life flask</div>
    <div class="charms">
      <div class="charm charm1">charm1</div>
      <div class="charm charm2">charm2</div>
      <div class="charm charm3">charm3</div>
    </div>
    <div class="mana flask">mana flask</div>
  </div>
</div>

<style>
  .character-inventory {
    --cell-size: 7rem;
    --item-gap: 2px;
    flex: 1;
    display: gird;
    place-content: center;
  }

  .gear {
    display: grid;
    grid-template-columns: repeat(8, var(--cell-size));
    grid-template-rows: repeat(6, var(--cell-size));
    gap: var(--item-gap);
  }
  :where(.gear) div {
    display: grid;
    place-items: center;
    background-color: var(--background-but-slightly-different);

    cursor: pointer;
    transition: background-color 0.05s;
  }
  :where(.gear) div:hover {
    background-color: var(--tile);
  }

  .helmet {
    grid-column: span 2 / span 2;
    grid-row: span 2 / span 2;
    grid-column-start: 4;
  }

  .chest {
    grid-column: span 2 / span 2;
    grid-row: span 3 / span 3;
    grid-column-start: 4;
    grid-row-start: 3;
  }

  .belt {
    grid-column: span 2 / span 2;
    grid-column-start: 4;
    grid-row-start: 6;
  }

  .gloves {
    grid-column: span 2 / span 2;
    grid-row: span 2 / span 2;
    grid-column-start: 2;
    grid-row-start: 5;
  }

  .boots {
    grid-column: span 2 / span 2;
    grid-row: span 2 / span 2;
    grid-column-start: 6;
    grid-row-start: 5;
  }

  .ring1 {
    grid-column-start: 3;
    grid-row-start: 4;
  }

  .ring2 {
    grid-column-start: 6;
    grid-row-start: 4;
  }

  .amulet {
    grid-column-start: 6;
    grid-row-start: 3;
  }

  .weapon1 {
    grid-column: span 2 / span 2;
    grid-row: span 3 / span 3;
    grid-column-start: 1;
    grid-row-start: 2;
  }

  .weapon2 {
    grid-column: span 2 / span 2;
    grid-row: span 3 / span 3;
    grid-column-start: 7;
    grid-row-start: 2;
  }
</style>
