<script lang="ts">
  import favicon from "#lib/assets/favicon2.svg";
  import type { LayoutProps } from "./$types";
  import "../reset.css";

  let { children }: LayoutProps = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
  <title>PoE Notes</title>
  <meta name="description" content="Tracking my personal characters" />
</svelte:head>

{@render children()}
