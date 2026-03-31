<script setup>
  import { ref } from 'vue';
  const inputValue = ref('')
  const allTask = ref([])
  const add = () => {
    allTask.value.push({ title : inputValue.value , id : Date.now() })
    inputValue.value = ''
  }


</script>

<template>
  <div>
    <form action="" @submit.prevent="add">
    <input type="text" placeholder="Ajouter Tâche" v-model="inputValue" />
    <button  :disabled="inputValue == ''"> Ajouter</button>
  </form>
  <ul>
    <li v-for="task in allTask" :key="task"><span>{{ task.title }}</span><button>Supprimer</button></li>
  </ul>
  </div>

</template>

<style scoped>
  div  , form {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 100vh;
    gap: 40px;
  }

  form {
    flex-direction: column;
  }

  form button {
    padding: 10px;
    width: 50%;
    border-radius: 10px;
    outline: none ;
    border-style: solid;
    color: white;
    background-color: transparent;

  }

  form button:hover {
    background-color: transparent;
    border-style: solid;
    outline: none ;
  }

  input {

    border-color: #18C8FF #18C8FF #933FFE  #933FFE ;
    outline: none ;
    padding: 10px ;
    border-radius: 10px ;
    background-color: transparent
  }

  input:focus {
    color: white;

  }

  input::placeholder {
    color: wheat
  }
  ul  {
    display: flex ;
    flex-direction: column ;
    gap: 15px
  }

  li {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    list-style: none;
  }

  span {
    color: white;
    font-size: 25px;
  }

  li button {
    padding: 8px;
    border-radius: 10px;
  }
</style>