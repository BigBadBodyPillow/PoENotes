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
</div>

<style>
  @property --slot-height {
    syntax: "<number>";
    initial-value: 1;
    inherits: false;
  }
  @property --slot-width {
    syntax: "<number>";
    initial-value: 1;
    inherits: false;
  }
  .character-inventory {
    --slot-size: 50px;
    --item-gap: var(--spacing-10);

    --gear-columns: 8;
    --gear-rows: 6;

    --horizontal-gap-count: 4;
    --vertical-gap-count: 2;
    flex: 1;
  }

  .gear {
    position: relative;
    width: calc(
      var(--slot-size) * var(--gear-columns) + var(--item-gap) * var(--horizontal-gap-count)
    );
    height: calc(var(--slot-size) * var(--gear-rows) + var(--item-gap) * var(--vertical-gap-count));
  }

  /* keep specificity low to stop overrideing variables */
  :where(.gear) div {
    --column-offset: 0;
    --column-gap-count: 0;
    --row-offset: 0;
    --row-gap-count: 0;

    position: absolute;
    left: calc(var(--slot-size) * var(--column-offset) + var(--item-gap) * var(--column-gap-count));
    top: calc(var(--slot-size) * var(--row-offset) + var(--item-gap) * var(--row-gap-count));

    background-color: rgb(87, 83, 83);

    width: calc(var(--slot-size) * var(--slot-width));
    height: calc(var(--slot-size) * var(--slot-height));
  }

  .helmet {
    --slot-height: 2;
    --slot-width: 2;
    --column-offset: 3;
    --column-gap-count: 2;
  }
  .chest {
    --slot-height: 3;
    --slot-width: 2;
    --column-offset: 3;
    --column-gap-count: 2;
    --row-offset: 2;
    --row-gap-count: 1;
  }
  .gloves {
    --slot-height: 2;
    --slot-width: 2;
    --column-offset: 1;
    --column-gap-count: 1;
    --row-offset: 4;
    --row-gap-count: 2;
  }

  .boots {
    --slot-height: 2;
    --slot-width: 2;
    --column-offset: 5;
    --column-gap-count: 3;
    --row-offset: 4;
    --row-gap-count: 2;
  }

  .belt {
    --slot-height: 1;
    --slot-width: 2;
    --column-offset: 3;
    --column-gap-count: 2;
    --row-offset: 5;
    --row-gap-count: 2;
  }

  .amulet {
    --slot-height: 1;
    --slot-width: 1;
    --column-offset: 5;
    --column-gap-count: 3;
    --row-offset: 2;
  }

  .ring1 {
    --slot-height: 1;
    --slot-width: 1;
    --column-offset: 2;
    --column-gap-count: 1;
    --row-offset: 3;
    --row-gap-count: 1;
  }

  .ring2 {
    --slot-height: 1;
    --slot-width: 1;
    --column-offset: 5;
    --column-gap-count: 3;
    --row-offset: 3;
    --row-gap-count: 1;
  }

  .weapon1 {
    --slot-height: 3;
    --slot-width: 2;
    --row-offset: 1;
    --row-gap-count: 1;
  }

  .weapon2 {
    --slot-height: 3;
    --slot-width: 2;
    --column-offset: 6;
    --column-gap-count: 4;
    --row-offset: 1;
    --row-gap-count: 1;
  }
</style>
