<script>
    export let task;
    export let toggle;
    export let remove;
  </script>
  
  <style>
    .todo {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #2b2b2b;
      padding: 10px;
      margin: 6px 0;
      border-radius: 8px;
      color: #f9f9f9;
    }
  
    .text {
      flex: 1;
      margin: 0 10px;
      text-decoration: none;
    }
  
    .done {
      text-decoration: line-through;
      color: #aaa;
    }
  
    input[type="checkbox"] {
      accent-color: #ff3e00; /* laranja do Svelte */
      transform: scale(1.2);
      cursor: pointer;
    }
  
    button {
      background: #ff3e00;
      border: none;
      border-radius: 6px;
      color: white;
      padding: 6px 10px;
      cursor: pointer;
    }
  
    button:hover {
      background: #e23a00;
    }
  </style>
  
  <div class="todo">
    <input type="checkbox" checked={task.done} on:change={() => toggle(task.id)} />
    <span class="text" class:done={task.done}>{task.text}</span>
    <button on:click={() => remove(task.id)}>Excluir</button>
  </div>
  