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
    <img class="avatar" src={AscendancyChieftain} alt="Chieftain" draggable="false" />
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
  <img class="banner" src={StandardBanner} alt="Standard Banner" draggable="false" />
</li>

<style>
  @property --grad-color-1 {
    syntax: "<color>";
    initial-value: transparent;
    inherits: false;
  }

  li {
    --space: 0.25em;
    --frame-width: 5%;
    --frame-background: rgb(218, 191, 173);
    --info-gap: 0.75rem;
    --info-background: light-dark(
      hsl(from var(--background) h s calc(l - 15)),
      hsl(from var(--background) h s calc(l + 10))
    );

    background: linear-gradient(to left, var(--info-background) 10%, var(--grad-color-1));
    display: flex;

    color: var(--accent);
    font-size: var(--font-22);

    -webkit-text-stroke: 1px hsl(from var(--accent) h s calc(l - 40));
    paint-order: stroke fill;

    opacity: 0.6;
    cursor: pointer;

    transition:
      opacity 0.15s,
      --grad-color-1 0.5s ease-out;
  }

  li:hover {
    opacity: 1;
    --grad-color-1: var(--info-background);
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
    gap: calc(var(--info-gap) / 1.5);
  }

  .name,
  .bottom {
    padding-inline: 1rem;
    margin-left: var(--info-gap);

    background-color: var(--info-background);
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

  img {
    user-select: none;
  }

  .banner {
    background-color: var(--info-background);
  }
</style>
