<script>
  import { cart } from '../stores.js';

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
  ];

  function addToCart(car) {
    cart.update(items => {
      if (!items.find(item => item.id === car.id)) {
        return [...items, car];
      }
      return items; 
    });
  }

  function viewDetails(car) {
    alert(`🚘 ${car.name}\n💲 Price: $${car.price}`);
  }
</script>

<main class="container">
  <h1>Available Cars for Sale</h1>
  <div class="grid">
    {#each cars as car}
      <article class="card">
        <img src={car.image} alt={car.name} class="car-image" />
        <div class="card-content">
          <h2>{car.name}</h2>
          <p class="price">${car.price.toLocaleString()}</p>
          <div class="buttons">
            <button class="btn-add" on:click={() => addToCart(car)}>Add to Cart</button>
            <button class="btn-details" on:click={() => viewDetails(car)}>Details</button>
          </div>
        </div>
      </article>
    {/each}
  </div>
</main>

<style>
  .container {
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 1rem;
    font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
      Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    color: #1e293b;
  }

  h1 {
    font-weight: 900;
    font-size: 2.5rem;
    margin-bottom: 2rem;
    text-align: center;
    color: #4f46e5;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
  }

  .card {
    background: white;
    border-radius: 15px;
    box-shadow: 0 10px 20px rgba(79, 70, 229, 0.15);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 35px rgba(79, 70, 229, 0.3);
  }

  .car-image {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-bottom: 1px solid #e0e7ff;
  }

  .card-content {
    padding: 1rem 1.5rem 2rem;
    flex-grow: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  h2 {
    font-size: 1.3rem;
    margin-bottom: 0.5rem;
    color: #1e293b;
  }

  .price {
    font-weight: 700;
    font-size: 1.15rem;
    color: #6b7280;
    margin-bottom: 1rem;
  }

  .buttons {
    display: flex;
    gap: 0.75rem;
  }

  button {
    flex-grow: 1;
    padding: 0.6rem 1rem;
    font-weight: 700;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.3s ease, box-shadow 0.3s ease;
    user-select: none;
  }

  .btn-add {
    background-color: #4f46e5;
    color: white;
    box-shadow: 0 8px 20px rgba(79, 70, 229, 0.4);
  }

  .btn-add:hover,
  .btn-add:focus-visible {
    background-color: #4338ca;
    box-shadow: 0 12px 28px rgba(67, 56, 202, 0.7);
  }

  .btn-details {
    background-color: #e0e7ff;
    color: #4f46e5;
  }

  .btn-details:hover,
  .btn-details:focus-visible {
    background-color: #c7d2fe;
  }

  @media (max-width: 600px) {
    h1 {
      font-size: 2rem;
    }

    .car-image {
      height: 150px;
    }
  }
</style>
