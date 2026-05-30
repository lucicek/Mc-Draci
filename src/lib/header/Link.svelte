<script>
  let { icon, name, path } = $props();
</script>

<a href={path} class="link">
  <img src={icon} alt="">
  <div>{name}</div>
</a>

<style>
  .link{
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    gap: 8px;
    text-decoration: none;
  }

  .link img{
    height: 32px;
  }

  .link div{
    font-size: 20px;
    color: white;
    font-weight: bold;

  }
</style>