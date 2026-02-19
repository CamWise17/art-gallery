<template>
  <div class="about-page">
    <h1>About My Process</h1>

    <AboutBox
      heading="My Style"
      text="I create hand‑crafted wood art. Every piece is made with time, care, and attention to detail."
    />

    <AboutBox
      heading="Where My Ideas Come From"
      text="Most of my ideas come from my own personal interests or from the people I make the art for. I like creating pieces that feel meaningful to someone."
    />

    <AboutBox
      heading="How I Work"
      text="My process is slow and intentional. I sketch out ideas, choose the right wood, and shape everything by hand so each piece feels unique."
    />
  </div>
</template>

<script>
import AboutBox from '../components/AboutBox.vue'

export default {
  components: { AboutBox }
}
</script>

<style>
.about-page {
  background: white;
  color: black;
  padding: 20px;
}

.about-page h1 {
  margin-bottom: 20px;
}
</style>
