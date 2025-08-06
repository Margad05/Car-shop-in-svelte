<script>
  import { cart } from '../stores.js';
  import { goto } from '@sapper/app'; 
  import HeroBanner from '../components/HeroBanner.svelte';
  import CarFilterForm from '../components/CarFilter.svelte';

  let cars = [
    { id: 1, name: 'Toyota Prius', price: 15000, image: '/images/excape.avif' },
    { id: 2, name: 'BMW i3', price: 22000, image: '/images/bwm.webp' },
    { id: 3, name: 'Tesla Model 3', price: 35000, image: '/images/model3.jpg' },
    { id: 4, name: 'Ford Mustang', price: 30000, image: '/images/ford.jfif' },
    { id: 5, name: 'Chevrolet Bolt', price: 18000, image: '/images/bolt.png' },
    { id: 6, name: 'Honda Civic', price: 16000, image: '/images/civic.avif' },
    { id: 7, name: 'Nissan Leaf', price: 14000, image: '/images/leaf.png' },
    { id: 8, name: 'Audi A4', price: 25000, image: '/images/audi.png' },
    { id: 9, name: 'Hyundai Ioniq', price: 20000, image: '/images/ioniq.webp' },
    { id: 10, name: 'Kia EV6', price: 27000, image: '/images/kia.jpg' },
  ];

  function addToCart(car) {
    cart.update(items => {
      if (!items.find(item => item.id === car.id)) {
        return [...items, car];
      }
      return items;
    });
    // goto('/cart');  
  }

  function viewDetails(car) {
    goto(`/car/${car.id}`);
  }

  let year = new Date().getFullYear();
</script>

<svelte:head>
  <link rel="stylesheet" href="/home.css" />
</svelte:head>

<main>
  <HeroBanner />
  <CarFilterForm />

  <h1 class="title">Available Cars</h1>
  <div class="car-grid">
    {#each cars as car}
      <div class="card">
        <img src={car.image} alt={car.name} />
        <h2>{car.name}</h2>
        <p class="price">${car.price}</p>
        <div class="button-row">
          <button on:click={() => addToCart(car)}>Сагс</button>
          <button on:click={() => viewDetails(car)}>Дэлгэрэнгүй</button>
        </div>
      </div>
    {/each}
  </div>
</main>

<footer>
  <div class="container">
    <p>© {year} Carshop.com. All rights reserved.</p>
  </div>

</footer>
