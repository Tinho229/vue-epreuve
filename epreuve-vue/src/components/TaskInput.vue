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
    <li v-for="task in allTask" :key="task">{{ task.title }}<button>Supprimer</button></li>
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

  ul li button {
    border-color: ;
  }
</style>