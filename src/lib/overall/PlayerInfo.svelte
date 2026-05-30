<script>
  import { gamemodes } from "$lib/gamemodes.svelte";
  import Tier from "./Tier.svelte";
  import First from '$lib/assets/overall-placement/1-shimmer.svg';
  import Second from '$lib/assets/overall-placement/2-shimmer.svg'
  import Third from '$lib/assets/overall-placement/3-shimmer.svg'
  import Other from '$lib/assets/overall-placement/other.svg'

  let positionImageSrc = $derived(null);
  let dialog;
  let player = $state(null);

  let gamemodesLowerCase = gamemodes.map(n => n.toLowerCase());

  gamemodesLowerCase.forEach((n, i, arr) => {
    arr[i] = n.toLowerCase();
  })

  export function closePlayerInfo() {
    dialog.close();
  }

  export function showPlayerInfo(playerTestData) {

    player = playerTestData;
    checkPlayerPosition();

    if (dialog.open) {
      dialog.close();
    }

    requestAnimationFrame(() => {
      dialog.showModal();
    });
  }

  function checkPlayerPosition() {
    if(player.position === 1){
        positionImageSrc = First
      } else if(player.position === 2) {
        positionImageSrc = Second
      } else if(player.position === 3) {
        positionImageSrc = Third
      } else if(player.position > 3){
        positionImageSrc = Other
    }
  }

</script>

<dialog 
  class="dialog" 
  bind:this={dialog} 
  onclick={(event) => {
    if (event.target === dialog) {
      dialog.close();
    }
  }}
>
  {#if player}
    <div class="close-button-container">
      <button 
          class="close-button" 
          onclick={() => {dialog.close()}}
          aria-label="Close dialog"
        >
        <svg stroke="currentColor" fill="#B4BDC7" stroke-width="0" viewBox="0 0 24 24" class="!size-10" height="1em" width="1em" xmlns="http://www.w3.org/2000/svg"><path d="m16.192 6.344-4.243 4.242-4.242-4.242-1.414 1.414L10.535 12l-4.242 4.242 1.414 1.414 4.242-4.242 4.243 4.242 1.414-1.414L13.364 12l4.242-4.242z"></path></svg>
      </button>
    </div>

    <div class="top-info">
      <div class="player-name-icon-container">
        <img 
          class="player-icon"
          class:top-1={player.position === 1}
          class:top-2={player.position === 2}
          class:top-3={player.position === 3}
          class:other={player.position > 3}
          src={`https://render.crafty.gg/3d/bust/${player.uuid}`} 
          alt={player.name}
        >
        <h2 class="player-name">{player.name}</h2>
      </div>
      

      <div class="player-title">{player.title}</div>

      <div class="player-region">{player.region}</div>

      <a href={`https://cs.namemc.com/profile/${player.uuid}`} class="player-namemc-link" target="_blank">
        <img class="namemc-icon" src="https://pt.minecraft.wiki/images/NameMC.png?f63c3" alt="namemc">
        <span>NameMC<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-square-arrow-out-up-right" aria-hidden="true"><path d="M21 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h6"></path><path d="m21 3-9 9"></path><path d="M15 3h6v6"></path></svg></span>
      </a>
    </div>

    <div class="down-info">
      <div class="position-container">
        <h2 class="position-title">POZICE</h2>
        <div class="position-top-container position-containers">
          <div class="position-overall-container">
            <img src={positionImageSrc} alt="position">
            <span>{player.position}.</span>
          </div>
          <div class="overall-title">
            <img src="/assets/gamemode-icons/overall.svg" alt="overall">
            <strong>OVERALL</strong>
            <span>({player.points} bodů)</span>
          </div>
        </div>
      </div>

      <div class="position-container">
        <h2 class="position-title">TIERS</h2>
        <div class="tiers-container position-containers">
          {#each gamemodesLowerCase as tier}
            <Tier player={player} tier={tier}/>
          {/each}
        </div>
      </div>
    </div>   
  {/if}
</dialog>

<style>
  .dialog{
    box-sizing: border-box;
    width: 100%;
    max-width: 516px;
    padding: 30px 42px;
    height: 90%;
    border: 0;
    background-color: #121822;
    border-radius: 25px;
    overflow-y: auto;
  }

  .dialog::backdrop{
    background-color: rgba(0, 0, 0, 0.5);
  }

  .close-button-container{
    display: flex;
    align-items: center;
    justify-content: end;
  }

  .close-button{
    background-color: #1E2939;
    border: none;
    border-radius: 1000px;
    height: 48px;
    width: 48px;
    transition: background-color 0.15s;
  }

  .close-button:hover{
    background-color: #1C2634;
  }

  .close-button svg{
    width: 100%;
    height: 100%;
  }

  .top-info{
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 8px 0;
    row-gap: 16px;
  }

  .player-name-icon-container{
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
  }

  .player-icon{
    width: 95px;
    height: 95px;
    border-width: 1.6px;
    border-style: solid;
    border-radius: 1000px;
    padding: 14px 7px 0px 7px;
    background-color: #1D293D;
  }

  .player-name{
    padding: 0;
    font-size: 30px;
    color: #CAD5E2;
    margin: 0;
  }

  .player-title{
    font-size: 18px;
    padding: 4px 12px;
    background-color: #414029;
    color: #FDE047;
    height: 30px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 19px;
  }

  .player-region{
    font-size: 20px;
    color: rgb(34, 42, 56);
    font-weight: bold;
  }

  .player-namemc-link{
    text-decoration: none;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 8px;
    height: 20px;
    background-color: #1E2939;
    border-radius: 15px;
    transition: background-color 0.15s;
  }

  .player-namemc-link:hover{
    background-color:#1D2736;
  }

  .player-namemc-link img{
    width: 20px;
    border-radius: 4px;
  }

  .player-namemc-link span{
    display: flex;
    gap: 4px;
    align-items: center;
    color: #99A1AB;
    transition: color 0.15s;
    font-size: 14px;
  }

  .player-namemc-link:hover span{
    color: #F9FAEF;
  }

  .down-info{
    display: flex;
    align-items:center;
    flex-direction: column;
    justify-content: start;
    gap: 24px;
  }

  .position-container{
    width: 100%;
  }

  .position-title{
    font-size: 24px;
    color: #99A1AF;
    font-weight: 500;
    margin: 0 0 8px 0;
  }

  .position-containers{
    background-color: #161E29;
    border: 2px #293342 solid; 
    width: 100%;
    border-radius: 10px;
    display: flex;
    justify-content: start;
    align-items: center;
  }

  .position-top-container{
    overflow-x: auto;
    overflow-y: hidden;
    gap: 8px;
    height: 44.8px;
  }

  .position-overall-container{
    height: 100%;
    position: relative;
  }

  .position-overall-container img{
    height: 100%;
  }

  .position-overall-container span{
    position: absolute;
    font-size: 36px;
    font-style: italic;
    font-weight: bold;
    color: white;
    left: 5px;
    top: 2px;
  }

  .overall-title{
    display: flex;
    align-items: center;
    justify-content: start;
    gap: 8px;
  }

  .overall-title img{
    width: 26px;
  }

  .overall-title strong{
    font-size: 24px;
    color: #FFFFFF;
  }

  .overall-title span{
    color: #90A1B9;
    font-size: 20px;
  }

  .top-1{
    border-color: #E5BA43;
  }

  .top-2{
    border-color: #879EA5;
  }

  .top-3{
    border-color: #B56326;
  }

  .other{
    border-color: #1E2634;
  }

  .tiers-container{
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding: 8px;
  }
</style>