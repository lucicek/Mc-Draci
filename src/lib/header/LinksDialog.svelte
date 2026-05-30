<script>
  import Link from './Link.svelte';
  import RankingsImage from '$lib/assets/header-icons/rankings.svg';
  import DiscordImage from '$lib/assets/header-icons/discord.svg';

  let dialog;

  export function closeDialog() {
    dialog.close();
  }

  export function showDialog() {
    dialog.showModal();
  }
</script>

<dialog bind:this={dialog}>
  <div class="close-button-container">
    <button class="close-button" onclick={closeDialog}>
      ✕
    </button>
  </div>

  <div class="link-container">
    <Link path='/' icon={RankingsImage} name="Rankings" />
    <Link path='https://discord.gg/fXgcPqfbU8' icon={DiscordImage} name="Discord" />
  </div>
</dialog>

<style>
  dialog {
    position: fixed;
    top: 0;
    right: 0;

    height: 100dvh;
    width: 60vw;

    margin: 0;
    border: none;

    transform: translateX(100%);
    transition: transform 0.25s ease;
    background-color: #121822;

    left: auto;
  }

  dialog[open] {
    transform: translateX(0);
  }

  dialog::backdrop {
    background: rgba(0,0,0,0.5);
  }

  .close-button{
    color: #B8BABD;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: transparent;
    border: none;
  }

  .close-button-container{
    display: flex;
    align-items: center;
    justify-content: end;
  }

  .link-container{
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: center;
    gap: 20px;
  }
</style>