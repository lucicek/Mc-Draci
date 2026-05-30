<script>
  import LeaderboardNavbar from './LeaderboardNavbar.svelte';
  import PlayerPositionOverall from '$lib/overall/PlayerPositionOverall.svelte';
  import TierColumn from './TierColumn.svelte';
  import { page } from '$app/state';

  let { data, type } = $props();

  let pathName = $derived(page.url.pathname.slice(1));
  const tiers = [1, 2, 3, 4, 5];
</script>

<div class='leaderboard-container'>
  <LeaderboardNavbar />
  {#if type === 'overall'}
    {#each data.players as player}
      <PlayerPositionOverall player={player} />
    {/each}
  {:else if type === 'gamemode'}
    <dir class="tier-column-container-container">
    <div class="tier-column-container">
      {#each tiers as tier}
        <TierColumn tier={tier} players={data.players.filter(player => player[pathName] === `HT${tier}` || player[pathName] === `LT${tier}`)} />
      {/each}
    </div>
    </dir>
  {/if}
  
</div>

<style>
  .leaderboard-container {
    display: flex;
    max-width: 1348.8px;
    width: 100%;
    margin: 0 auto;
    background-color: #121822;
    border-bottom-left-radius: 10px;
    border-bottom-right-radius: 10px;
    border-top-right-radius: 10px;
    border: solid #18202A 2px;
    margin-top: -2px;
    padding: 10px 35px;
    gap: 8px;
    flex-direction: column;

    box-sizing: border-box;
  }

  .tier-column-container {
  display: grid;
  grid-template-columns: repeat(5, minmax(240px, 1fr));
  gap: 8px;
  width: 100%;
}

  .tier-column-container-container{
    overflow-x:auto;
    padding: 0 0 10px 0;
  }
</style>