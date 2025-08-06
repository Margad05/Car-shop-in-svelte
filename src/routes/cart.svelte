<script>
  import { goto } from '@sapper/app';
</script>

<main class="cart-empty-container">
  <div class="cart-card">
    <h1>Таны сагс хоосон байна</h1>
    <p>Сагсанд одоогоор ямар ч машин нэмэгдээгүй байна.</p>
    <button on:click={() => goto('/')}>Нүүр хуудас руу буцах</button>
  </div>
</main>

<style>
  .cart-empty-container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 80vh;
    background: linear-gradient(135deg, #e2e8f0, #f8fafc);
    padding: 2rem;
  }

  .cart-card {
    background: #ffffff;
    padding: 3rem 3rem;
    border-radius: 1.25rem;
    box-shadow:
      0 15px 25px rgba(0, 0, 0, 0.12),
      0 5px 15px rgba(0, 0, 0, 0.06);
    text-align: center;
    max-width: 450px;
    width: 100%;
    animation: fadeIn 0.6s ease-in-out;
    user-select: none;
  }

  .cart-card h1 {
    margin-bottom: 1.25rem;
    font-size: 2.25rem;
    font-weight: 700;
    color: #1e293b; /* dark slate */
  }

  .cart-card p {
    margin-bottom: 2rem;
    font-size: 1.125rem;
    color: #475569; /* cool gray */
    line-height: 1.5;
  }

  .cart-card button {
    background: linear-gradient(135deg, #4f46e5, #4338ca);
    color: white;
    padding: 0.75rem 2rem;
    border: none;
    border-radius: 0.75rem;
    font-size: 1.125rem;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 8px 15px rgba(79, 70, 229, 0.4);
    transition: background 0.3s ease, box-shadow 0.3s ease, transform 0.15s ease;
  }

  .cart-card button:hover {
    background: linear-gradient(135deg, #4338ca, #3730a3);
    box-shadow: 0 12px 25px rgba(67, 56, 202, 0.6);
    transform: scale(1.05);
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
</style>
