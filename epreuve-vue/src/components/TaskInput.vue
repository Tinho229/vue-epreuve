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
  <form action="" @submit.prevent="add">
    <input type="text" placeholder="Ajouter Tâche" v-model="inputValue" />
    <button  :disabled="inputValue == ''"> Ajouter</button>
  </form>



</template>

<style scoped>
</style>