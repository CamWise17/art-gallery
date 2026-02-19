<template>
  <div class="card">
    <img :src="img" :alt="title" />
    <h3>{{ title }}</h3>
  </div>
</template>

<script>
export default {
  props: ['img', 'title']
}
</script>

<style>
.card {
  width: 250px;
  text-align: center;
}
img {
  width: 100%;
  border-radius: 8px;
}
</style>
