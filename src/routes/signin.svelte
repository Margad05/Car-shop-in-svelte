<script>
  import { goto } from '@sapper/app'; 

  let email = '';
  let password = '';
  let errorMessage = '';

  function validateEmail(email) {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  async function handleSubmit(e) {
    e.preventDefault();
    errorMessage = '';

    if (!validateEmail(email)) {
      errorMessage = 'Имэйл хаягаа зөв оруулна уу.';
      return;
    }

    if (password.length < 6) {
      errorMessage = 'Нууц үг дор хаяж 6 тэмдэгттэй байх ёстой.';
      return;
    }

    try {
      goto('/home');
    } catch (err) {
      errorMessage = 'Нэвтрэх үед алдаа гарлаа. Дахин оролдоно уу.';
    }
  }
</script>

<main class="signin-container" aria-label="Нэвтрэх хуудас">
  <form class="signin-form" on:submit={handleSubmit} novalidate>
    <h1>Нэвтрэх</h1>

    {#if errorMessage}
      <p class="error" role="alert">{errorMessage}</p>
    {/if}

    <label for="email">Имэйл хаяг</label>
    <input
      id="email"
      type="email"
      bind:value={email}
      placeholder="name@example.com"
      required
      autocomplete="email"
    />

    <label for="password">Нууц үг</label>
    <input
      id="password"
      type="password"
      bind:value={password}
      placeholder="••••••••"
      required
      minlength="6"
      autocomplete="current-password"
    />

    <button type="submit">Нэвтрэх</button>
  </form>
</main>

<style>
  .signin-container {
    min-height: 80vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #eef2ff, #f9fafb);
    padding: 2rem;
    font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
      Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
  }

  .signin-form {
    background: rgba(255 255 255 / 0.85);
    backdrop-filter: saturate(180%) blur(12px);
    -webkit-backdrop-filter: saturate(180%) blur(12px);
    border-radius: 1rem;
    box-shadow: 0 12px 28px rgba(99, 102, 241, 0.18);
    padding: 3rem;
    max-width: 400px;
    width: 100%;
    box-sizing: border-box;
    text-align: center;
    user-select: none;
  }

  h1 {
    margin-bottom: 1.5rem;
    color: #1e293b;
    font-weight: 800;
    font-size: 2rem;
  }

  label {
    display: block;
    margin-bottom: 0.25rem;
    font-weight: 600;
    color: #334155;
    text-align: left;
  }

  input {
    width: 100%;
    padding: 0.65rem 1rem;
    margin-bottom: 1.5rem;
    font-size: 1rem;
    border-radius: 12px;
    border: 1.5px solid #cbd5e1;
    box-sizing: border-box;
    transition: border-color 0.3s ease, box-shadow 0.3s ease;
    font-family: inherit;
  }

  input:focus {
    outline: none;
    border-color: #6366f1;
    box-shadow: 0 0 8px rgba(99, 102, 241, 0.5);
  }

  .error {
    color: #dc2626;
    font-weight: 600;
    margin-bottom: 1rem;
    text-align: center;
  }

  button {
    background: linear-gradient(135deg, #4f46e5, #4338ca);
    color: white;
    padding: 0.75rem 2.5rem;
    font-size: 1.125rem;
    font-weight: 700;
    border: none;
    border-radius: 14px;
    cursor: pointer;
    box-shadow: 0 10px 28px rgba(79, 70, 229, 0.5);
    transition: background 0.3s ease, box-shadow 0.3s ease, transform 0.15s ease;
    user-select: none;
  }

  button:hover,
  button:focus-visible {
    background: linear-gradient(135deg, #4338ca, #3730a3);
    box-shadow: 0 14px 36px rgba(67, 56, 202, 0.7);
    transform: scale(1.05);
    outline: none;
  }

  @media (max-width: 600px) {
    .signin-form {
      padding: 2rem;
      max-width: 90vw;
    }

    h1 {
      font-size: 1.6rem;
    }

    button {
      width: 100%;
      font-size: 1rem;
      padding: 0.7rem 0;
    }
  }
</style>
