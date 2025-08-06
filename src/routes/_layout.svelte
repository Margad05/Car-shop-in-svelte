<script>
  import '../stores.js';
</script>

<svelte:head>
  <link rel="stylesheet" href="/global.css">
</svelte:head>

<main>
  <nav>
    <div class="nav-content">
    <ul class="nav-menu">
    <a href="/">Home</a>
    
    <a href="/CarForSale">Cars for sale</a>
    <a href="/cart">Cart</a>
    <a href="/signin">Sign in <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="white" viewBox="0 0 24 24" style="display:inline-block; vertical-align:middle; margin-right:4px;">
    <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 
    1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 
    4v2h16v-2c0-2.66-5.33-4-8-4z"/>
  </svg>
  
</a>


  </nav>
  <slot />
</main>

