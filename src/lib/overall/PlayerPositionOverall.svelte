<script>
  import { gamemodes } from '$lib/gamemodes.svelte.js';
  import PlayerInfo from './PlayerInfo.svelte';
  import Tier from './Tier.svelte';
  import First from '$lib/assets/overall-placement/1-shimmer.svg';
  import Second from '$lib/assets/overall-placement/2-shimmer.svg'
  import Third from '$lib/assets/overall-placement/3-shimmer.svg'
  import Other from '$lib/assets/overall-placement/other.svg'

  let { player } = $props();
  let gamemodesLowerCase = gamemodes.map(n => n.toLowerCase());

  let playerInfoRef;
  function showPlayerInfoRef() {
    playerInfoRef.showPlayerInfo(player);
  }

  const positionClasses = {
    1: First,
    2: Second,
    3: Third
  };

  let positionSrc = $derived(positionClasses[player.position] || Other);

  gamemodesLowerCase.forEach((n, i, arr) => {
    arr[i] = n.toLowerCase();
  })
</script>

<PlayerInfo bind:this={playerInfoRef} />

<button onclick={showPlayerInfoRef} class='player-position-overall'>
  <div class="left">
    <div class='player-position'>
      <img class='position-image' alt="src" src={positionSrc} />
      <div class='on-position'>
        {player.position}.
        <img class='player-image' alt="src" src={`https://render.crafty.gg/3d/bust/${player.name}`} />
      </div>
    </div>
    <div class="details-left">
      <h2 class="name">{player.name}</h2>
      <div class="player-titles">
        {player.title}
        <span class="overall-points">({player.points} bodů)</span>
      </div>
    </div>
  </div>
  
  <div class='right'>
    <div class="player-region-container">
      <div 
        class="player-region"
        class:br={player.regionShortcut === 'Br'}
        class:hr={player.regionShortcut === 'Hr'}
      >
        {player.regionShortcut}
      </div>
    </div>
    <div class='tiers-details'>
      {#each gamemodesLowerCase as tier}
        <Tier player={player} tier={tier} />
      {/each}
      
    </div>
  </div>
</button>

<style>
  .player-position-overall {
    appearance: none;
    border: #18202A 2px solid;
    background-color: #141B26;

    font: inherit;
    color: inherit;
    text-align: left;

    cursor: pointer;

    width: 100%;
    height: 76.8px;

    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 0px 16px 0px 0;
    border-radius: 15px;

    transition: transform 0.2s;
    box-sizing: border-box;
  }

  .player-position-overall:hover {
    background-color: #1E2939;
    transform: translateX(-15px);
  }

  .left{
    display: flex;
    flex-direction: row;
    min-width: 0;
    flex: 1;
  }

  .player-position {
    position: relative;
    display: flex;
    width: 160px;
    height: 56px;
  }

  .name{
    color: #CAD5E2;
    margin: 0;
  }

  .position-image {
    width: 160px;
    height: 56px;
    display: block;
  }

  .on-position {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    font-style: italic;
    font-size: 34px;
    font-weight: bold;
    color: white;
    padding: 0;
    margin: 0;
  }

  .player-image {
    width: 56px;
    height: 56px;
    margin-right: 15%;
    z-index: 100;
  }

  .details-left{
    margin-left: 10px;
    min-width: 0;
  }

  .player-titles{
    text-overflow: ellipsis;
    white-space: nowrap;
    overflow: hidden;
    margin-top: 7px;
    color: #90A1B9;
  }

  .overall-points{
    color: #455565;
  }

  .right{
    height: 100%;
    display: flex;
    flex-direction: row;
  }

  .player-position-overall:hover .player-region-container{
    background-color: #202C3C;
  }

  .player-region-container{
    height: 100%;
    background-color: #171F2B;
    align-items: center;
    align-items: center;
    display: flex;
    padding: 0 16px;
  }

  .player-region{
    height: 24px;
    width: 24px;
    padding: 8px;

    font-size: 20px;
    font-weight: bold;
    border-radius: 10px;
  }

  .player-region.br{
    background-color: #442228;
    color: #D95C6A;
  }

  .player-region.hr{
    background-color: #1C3E20;
    color: #89F19C;
  }

  .tiers-details{
    display: flex;
    flex-direction: row;
    column-gap: 5px;
    margin-left: 18px;
  }

  .name,
  .player-titles{
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  @media (max-width: 936px) {
  .player-position-overall {
    display: grid;

    grid-template-columns: 1fr auto;
    grid-template-rows: auto auto;

    row-gap: 12px;

    align-items: start;

    height: auto;
    padding: 10px 16px 10px 0;
  }

  .left {
    grid-column: 1;
    grid-row: 1;
  }

  .player-region-container {
    grid-column: 2;
    grid-row: 1;

    background-color: transparent;
    height: auto;
  }

  .right {
    display: contents;
  }

  .tiers-details {
    grid-column: 1 / 3;
    grid-row: 2;

    margin-left: 0;
    flex-wrap: wrap;
    gap: 5px;
  }
}
</style>