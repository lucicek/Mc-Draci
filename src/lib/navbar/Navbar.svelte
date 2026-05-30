<script>
  import GamemodeLink from './GamemodeLink.svelte';
  import { gamemodes } from "$lib/gamemodes.svelte.js";
</script>

<div class="navbar">
  <GamemodeLink path="" name="Overall" />
  {#each gamemodes as gamemode (gamemode)}
    <GamemodeLink path={gamemode.toLowerCase()} name={gamemode} />
  {/each}
</div>

<style>
  .navbar{
    color: white;
    margin: 51px auto 0;
    display: flex;
    flex-direction: row;
    align-items: center;
    column-gap: 5px;
    width: 100%;
    max-width: 1348.8px;
    z-index: 1000;
    overflow-x: auto;
    flex-wrap: nowrap;
  }

  @media (max-width: 1205px) {
    .navbar{
      margin-bottom: 2px;
      z-index: 2000;
    }
  }
</style>