<script>
  let name = 'world';
  let count = $state(0);
  let double = $derived(count * 2);

  $effect(() => {
    console.log('count changed to', count);
  })

</script>

<main>
  <h1>Hello {name}</h1>
  <h2>{count}</h2> 
  <h2>{double}</h2> 
  <button onclick={() => count++}>Clica aqui</button>
</main>