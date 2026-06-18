<script setup lang="ts">
import { onMounted } from 'vue';


onMounted(() => { 
  const preLoader = document.querySelector('#pre-loader')
  preLoader.style.display = 'none'
})

</script>

<template>
  <div>
    <router-view/>
  </div>
</template>

<style scoped>
</style>
