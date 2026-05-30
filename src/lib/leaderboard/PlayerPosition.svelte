<script>
  import { page } from '$app/state';
  import PlayerInfo from '$lib/overall/PlayerInfo.svelte';
  let { player } = $props();

  let pathName = $derived(page.url.pathname.slice(1));

  let dialog;
</script>

<PlayerInfo bind:this={dialog} />

<button
  onclick={() => {dialog.showPlayerInfo(player)}}
  class:ht={player[pathName].startsWith('HT')}
  class:lt={player[pathName].startsWith('LT')}
  class:br={player.regionShortcut === 'Br'}
  class:hr={player.regionShortcut === 'Hr'}
  class='player-position'
>
  <span class="player-region">
    {player.regionShortcut}
  </span>
  <img class="player-icon" src={`https://render.crafty.gg/3d/bust/${player.uuid}`} alt="">
  <span class="player-name">
    {player.name}
  </span>
  <div class="ht-or-lt-icon-container">
    {#if player[pathName].startsWith('HT')}
      <svg stroke="currentColor" fill="currentColor" stroke-width="0" viewBox="0 0 24 24" height="28" width="32" xmlns="http://www.w3.org/2000/svg"><path fill="none" d="M0 0h24v24H0z"></path><path d="M6 17.59 7.41 19 12 14.42 16.59 19 18 17.59l-6-6z"></path><path d="m6 11 1.41 1.41L12 7.83l4.59 4.58L18 11l-6-6z"></path></svg>
    {:else}
      <svg stroke="currentColor" fill="currentColor" stroke-width="0" viewBox="0 0 24 24" height="28" width="32" xmlns="http://www.w3.org/2000/svg"><path fill="none" d="M0 0h24v24H0V0z"></path><path d="M7.41 15.41 12 10.83l4.59 4.58L18 14l-6-6-6 6 1.41 1.41z"></path></svg>
    {/if}
  </div>
</button>

<style>
  .player-position{
    width: 100%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: start;
    border: none;
    height: 36px;
    padding: 0;
    gap: 8px;
  }

  .ht{
    background-color: #263244;
    color: #3D526F;
  }

  .ht:hover{
    background-color: #3E4F68;
    color: #637998;
  }

  .lt{
    background-color: #161E2A;
    color: #253449;
  }

  .lt:hover{
    background-color: #263242;
    color: #374D6C;
  }

  .br{
    border-left: #D95C6A 2px solid;
  }

  .br .player-region{
    background-color: #442228;
    color: #D95C6A;
  }

  .hr{
    border-left: #89F19C 2px solid;
  }

  .hr .player-region{
    background-color: #1C3E20;
    color: #89F19C;
  }

  .player-region{
    flex-shrink: 0;
    display: flex;
    overflow: hidden;
    width: 0px;
    height: 100%;
    margin: 0;
    padding: 0;
    align-items: center;
    justify-content: center;
    font-size: 18px;
    font-weight: bold;
    transition: width 0.15s;
  }

  .player-position:hover .player-region{
    width: 36px;
  }

  .player-icon{
    width: 30px;
  }

  .player-name{
    color: #F9FAE3;
    font-size: 16px;
  }

  .ht-or-lt-icon-container{
    margin-left: auto;
    display: flex;
    align-items: center;
    justify-content: end;
    flex-shrink: 0;
  }
</style>