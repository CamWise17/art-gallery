<template>
  <div>
    <h1>My Art</h1>

    <div class="grid">
      <ArtCard img="/src/assets/myart1.jpeg" title="Artwork 1" />
      <ArtCard img="/src/assets/myart2.jpeg" title="Artwork 2" />
      <ArtCard img="/src/assets/myart3.jpeg" title="Artwork 3" />
      <ArtCard img="/src/assets/myart4.jpeg" title="Artwork 4" />
      <ArtCard img="/src/assets/myart5.jpeg" title="Artwork 5" />
    </div>
  </div>
</template>

<script>
import ArtCard from '../components/ArtCard.vue'

export default {
  components: { ArtCard }
}
</script>

<style>
.grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}
</style>
