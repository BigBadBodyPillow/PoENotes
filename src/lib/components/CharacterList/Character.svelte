<script lang="ts">
  import { type Ascendancy } from "#lib/data/ascendancies.ts";

  type Props = {
    // avatarSrc: HTMLImageElement["src"];
    name: string;
    level: number;
    ascendancy: Ascendancy;
    league: string;
  };

  const { name, level, ascendancy, league }: Props = $props();

  import AscendancyChieftain from "#lib/assets/Ascendancy_Chieftain.png";
  import StandardBanner from "#lib/assets/leagueBanners/64px-Standard_league_banner.png";
</script>

<li>
  <div class="avatar-frame">
    <img class="avatar" src={AscendancyChieftain} alt="Chieftain" />
  </div>
  <div class="info">
    <span class="name">{name}</span>

    <div class="bottom">
      <p class="start">
        Level
        <span class="level">{level}</span> <span class="ascendancy">{ascendancy}</span>
      </p>

      <p class="right"><span class="league">{league}</span> League</p>
    </div>
  </div>
  <img class="banner" src={StandardBanner} alt="Standard Banner" />
</li>

<style>
  li {
    --space: 0.25em;
    --frame-width: 5%;
    --frame-background: rgb(218, 191, 173);

    background: linear-gradient(to bottom, gainsboro, gainsboro 50%, black 50%, black);
    display: flex;
    gap: 3rem;

    color: var(--accent);
    font-size: var(--font-22);

    -webkit-text-stroke: 1px hsl(from var(--accent) h s calc(l - 40));
    paint-order: stroke fill;
  }

  span,
  p {
    display: grid;
    align-items: center;
  }

  .avatar-frame {
    position: relative;
  }
  .avatar-frame::after {
    content: "";
    position: absolute;
    inset: 0;
    background-color: var(--frame-background);

    clip-path: polygon(
      0% 0%,
      100% 0%,
      100% 100%,
      0% 100%,
      var(--frame-width) calc(100% - var(--frame-width)),
      calc(100% - var(--frame-width)) calc(100% - var(--frame-width)),
      calc(100% - var(--frame-width)) var(--frame-width),
      var(--frame-width) var(--frame-width),
      var(--frame-width) calc(100% - var(--frame-width)),
      0% 100%
    );
  }
  .avatar {
    display: block;

    width: 159px;
    aspect-ratio: 4/3;
    background-color: var(--background);
  }

  .info {
    flex: 1;

    display: flex;
    flex-direction: column;
  }

  .name {
    flex: 1;
    font-size: var(--font-32);
    font-weight: bold;
  }

  .bottom {
    flex: 1;

    display: flex;
    justify-content: space-between;
  }

  .bottom p {
    display: flex;
  }

  /* mimic a space */
  .start .level /* between 'level' and the number */,
  .level + .ascendancy /* between the number and the adcendancy */ {
    margin-left: var(--space);
  }
  .right .league /* the league and "league" */ {
    margin-right: var(--space);
  }
</style>
