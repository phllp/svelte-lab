<script>
  import Todo from './Todo.svelte';

  let todos = $state([]);
  let newTask = $state("");

  // carregar do localStorage na inicialização
  $effect(() => {
    const saved = localStorage.getItem("todos");
    if (saved) {
      todos = JSON.parse(saved);
    }
  });

  // sempre que "todos" mudar, salva no localStorage
  $effect(() => {
    localStorage.setItem("todos", JSON.stringify(todos));
  });

  function addTask() {
    if (newTask.trim() === "") return;

    todos = [
      ...todos,
      { id: Date.now(), text: newTask.trim(), done: false }
    ];
    newTask = "";
  }

  function toggleTask(id) {
    todos = todos.map(t =>
      t.id === id ? { ...t, done: !t.done } : t
    );
  }

  function removeTask(id) {
    todos = todos.filter(t => t.id !== id);
  }

  function handleKey(e) {
    if (e.key === "Enter") {
      addTask();
    }
  }
</script>

<style>
  main {
    max-width: 500px;
    margin: 50px auto;
    background: #1a1a1a;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 0 20px rgba(0,0,0,0.5);
    font-family: Arial, sans-serif;
  }

  h1 {
    color: #ff3e00;
    text-align: center;
  }

  .input-area {
    display: flex;
    margin-bottom: 20px;
  }

  input[type="text"] {
    flex: 1;
    padding: 10px;
    border-radius: 8px 0 0 8px;
    border: none;
    outline: none;
    font-size: 16px;
  }

  button.add {
    background: #ff3e00;
    color: white;
    border: none;
    border-radius: 0 8px 8px 0;
    padding: 10px 16px;
    cursor: pointer;
    font-size: 16px;
  }

  button.add:hover {
    background: #e23a00;
  }
</style>

<main>
  <h1>Todo List 📝</h1>

    <!-- 
    bind:value={newTask}
    Two-way binding (ligação de mão dupla) entre o valor do campo <input> e a variável newTask.
    Isso significa:
    Se o usuário digitar algo no input, newTask é atualizado automaticamente.
    Se o código mudar newTask, o campo <input> também muda automaticamente. 
    -->
  <div class="input-area">  
    <input
      type="text"
      placeholder="Digite sua tarefa..."
      bind:value={newTask}
      onkeydown={handleKey}
    />
    <button class="add" onclick={addTask}>Adicionar</button>
  </div>
  {#each todos as task (task.id)}
    <Todo {task} toggle={toggleTask} remove={removeTask} />
  {/each}
</main>
