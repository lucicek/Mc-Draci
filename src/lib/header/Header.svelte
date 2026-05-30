<script>
  import HeaderLink from './HeaderLink.svelte';
  import Logo from '$lib/assets/header-icons/home-icon.png';
  import RankingsImage from '$lib/assets/header-icons/rankings.svg';
  import DiscordImage from '$lib/assets/header-icons/discord.svg';
  import PlayerInfo from '$lib/overall/PlayerInfo.svelte';
  import LinksDialog from './LinksDialog.svelte';

  let { players } = $props();
  let playerInfoRef;
  let searchValue = $state('');
  let linksDialog;

  function showPlayerInfoRef(playerData) {
    playerInfoRef.showPlayerInfo(playerData);
  }

  function search(event) {
    if(event.key === 'Enter'){
      searchPlayer(searchValue);
    }
  }

  function searchPlayer(name) {
    const player = players.find((user) => {
      return user.name === name;
    })

    if(player){
      showPlayerInfoRef(player);
      searchValue = '';
    }else {
      console.log('chyba');
    }
  }
</script>

<LinksDialog bind:this={linksDialog}/>

<PlayerInfo bind:this={playerInfoRef} />

<div class='header'>
  <a href="/">
    <img class='logo' alt="logo" src={Logo} />
  </a>

  <div class="header-links">
    <HeaderLink name={'Rankings'} image={RankingsImage} path={'/'} />
    <HeaderLink name={'Discord'} image={DiscordImage} path={'https://discord.gg/fXgcPqfbU8'} />
  </div>
  <div class="reight-side-container">
    <div class="searchbar-container">
      <svg class="searchbar-logo" stroke="currentColor" fill="currentColor" stroke-width="0" viewBox="0 0 24 24" height="28" width="28" xmlns="http://www.w3.org/2000/svg"><path d="M10 18a7.952 7.952 0 0 0 4.897-1.688l4.396 4.396 1.414-1.414-4.396-4.396A7.952 7.952 0 0 0 18 10c0-4.411-3.589-8-8-8s-8 3.589-8 8 3.589 8 8 8zm0-14c3.309 0 6 2.691 6 6s-2.691 6-6 6-6-2.691-6-6 2.691-6 6-6z"></path></svg>
      <input bind:value={searchValue} onkeydown={search} class="searchbar" type="text" placeholder="Vyhledat hráče..." />
    </div>
    <button onclick={linksDialog.showDialog} aria-label="button" class="dialog-links-button">
      <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-menu fill-muted" aria-hidden="true"><path d="M4 5h16"></path><path d="M4 12h16"></path><path d="M4 19h16"></path></svg>
    </button>

  </div>
  
  
</div>

<style>
  .header{
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    max-width: 1344.8px;
    width: 100%;
    margin: 0 auto; 
    background-color: #121822;
 
    padding: 0 16px;
    border: solid #18202A 2px;
    box-sizing: border-box;
    height: 60px;
    border-radius: 10px;

    align-items: center;
    overflow-x: auto;
    min-width: 0;
    flex-shrink: 2;
  }

  .logo {
    width: clamp(90px, 30vw, 160px);
    height: auto;
    flex-shrink: 1;
  }

  .header-links{
    display: flex;
    flex-direction: row;
    justify-content: space-between;
  }

  .searchbar-container{
    color: #99A1AF;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 192px;
    height: 40px;
    padding: 0 8px;
    gap: 6px;
    border-radius: 20px;
    background-color: #1A222F;
  }

  .searchbar-logo{
    height: 19.5px;
    flex: 1;
  }

  .searchbar{
    height: 24px;
    border: none;
    background-color: transparent;
    padding: 0;
    margin: 0;
    color: #99A1AF;
    font-size: 16px;
    flex: 7;
    min-width: 0;
  }

  .searchbar::placeholder{
    color: #596268;
  }

  .searchbar:focus {
    outline: none;
  }

  .reight-side-container{
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
  }

  .dialog-links-button{
    display: none;
    color: white;
    border: none;
    background-color: transparent;
  }

  @media (max-width: 680px){
    .dialog-links-button{
      display: block;
    }
  }

  @media (max-width: 400px){
    .searchbar-container{

    width: 120px;

    }
  }
</style>