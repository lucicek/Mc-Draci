<script>
  import { page } from '$app/state';
  import PlayerPosition from './PlayerPosition.svelte';

  let { players, tier } = $props();

  let pathName = $derived(page.url.pathname.slice(1));

  const sortedPlayers = $derived(
    [...players].sort((a, b) => {
      const aIsHT1 = a[pathName].startsWith("HT");
      const bIsHT1 = b[pathName].startsWith("HT");

      if (aIsHT1 && !bIsHT1) return -1;
      if (!aIsHT1 && bIsHT1) return 1;

      return 0;
    })
  );
</script>

<div class="tier-column">
  <div class={`top t${tier}`}>
    {#if tier === 1}
      <img class="tier-icon" src='/assets/tier-icons/tier_1.svg' alt="">
    {:else if tier === 2}
      <img class="tier-icon" src='/assets/tier-icons/tier_2.svg' alt="">
    {:else if tier === 3}
      <img class="tier-icon" src='/assets/tier-icons/tier_3.svg' alt="">
    {:else}
      <div></div>
    {/if}
    <span class="tier-title"> Tier {tier}</span>
  </div>
  <div class="player-position-container">
    {#each sortedPlayers as player}
      <PlayerPosition
        player={player} 
      />
    {/each}
  </div>
  
</div>

<style>
  .top{
    display: flex;
    align-items: center;
    justify-content: center;
    height: 56px;
    gap: 8px;
    border-top-left-radius: 14px;
    border-top-right-radius: 14px;
  }

  .top span{
    font-size: 26px;
    font-weight: bold;
  }

  .top img{
    width: 32px;
  }

  .t1{
    background-color: #41361B;
  }

  .t1 span{
    color: #F0B857;
  }

  .t2{
    background-color: #343843;
  }

  .t2 span{
    color: #A9B1B9;
  }

  .t3{
    background-color: #352620;
  }

  .t3 span{
    color: #D59161;
  }

  .t4{
    background-color: #161E2A;
  }

  .t4 span{
    color: #B1C0CC;
  }

  .t5{
    background-color: #161E2A;
  }

  .t5 span{
    color: #B1C0CC;
  }

  .player-position-container{
    margin-top: 2px;
    width: 100%;
    display: grid;
    grid-template-columns: 1fr;
    row-gap: 2px;
  }
</style>