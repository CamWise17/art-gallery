<template>
  <div class="box">
    <h2>{{ heading }}</h2>
    <p>{{ text }}</p>
  </div>
</template>

<script>
export default {
  props: ['heading', 'text']
}
</script>

<style>
.box {
  padding: 20px;
  background: #fafafa;
  border-radius: 8px;
  margin-bottom: 20px;
}
</style>
