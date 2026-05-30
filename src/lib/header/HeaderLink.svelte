<script>
  let { path, image, name } = $props();
</script>

<a href={path} class="header-link">
  <img src={image} alt={name} />
  <span>{name}</span>
</a>

<style>
  .header-link{
    display: flex;
    align-items: center;
    column-gap: 10px;
    padding: 8px 14px;
    border-radius: 8px;
    color: #99A1AF;
    text-decoration: none;
    cursor: pointer;
    transition: background-color 0.15s, color 0.15s;
    overflow: hidden;
  }

  .header-link:hover{
    background-color: #1A2432;
    color: white;
  }

  .header-link img{
    height: 24px;
  }

  .header-link span{
    font-size: 19px;
  }

  @media (max-width: 680px){
    .header-link{
      display: none;
    }
  }
</style>