<script context="module">
  import { cars } from '../../car.js';

  /** @type {import('@sveltejs/kit').Load} */
  export async function load({ params }) {
    const id = Number(params.id);
    const car = cars.find(c => c.id === id);

    if (!car) {
      return {
        status: 404,
        error: new Error('Car not found')
      };
    }

    return {
      props: { car }
    };
  }
</script>

<script>
  export let car;
</script>

<main>
  <h1>{car.name}</h1>
  <img src={car.image} alt={car.name} style="max-width: 400px; border-radius: 12px;" />
  <p>Үнэ: ${car.price}</p>
  <p>{car.description}</p>
  <button on:click={() => history.back()}>Буцах</button>
</main>
