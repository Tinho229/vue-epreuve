<script setup>

</script>

<template>
 <ul>
    <li v-for="task in allTask" :key="task">{{ task.title }}<button>Supprimer</button></li>
  </ul>
</template>

<style scoped>
</style>