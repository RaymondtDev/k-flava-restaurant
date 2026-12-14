<script setup>
import { ref } from "vue";
import Dishes from "../components/Dishes.vue";
import { menuItems } from "../menu-items";
const deals = menuItems.items.filter((i) => i.category === "special-deal");
const slides = [
  ["/ribs.png", "BBQ Baby Back Ribs"],
  [deals[1].thumbnail, "Pepperoni Pizza Combo"],
  [deals[0].thumbnail, "BBQ Quarter Chicken"],
];
const slide = ref(0);
</script>
<template>
  <section class="hero">
    <img class="photo" :src="slides[slide][0]" :alt="slides[slide][1]" />
    <div class="wrap">
      <div class="eyebrow">
        <svg
          width="19"
          height="21"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M12 22S4 14 4 9a8 8 0 0116 0q0 5-8 13Z" />
          <circle cx="12" cy="9" r="3" /></svg
        >KwaMhlanga, Mpumalanga
      </div>
      <h1>
        Real Kasi<br /><em
          >Flava.<svg viewBox="0 0 300 22">
            <path
              fill="currentColor"
              d="M0 16Q112 -8 300 7L271 9L293 13Q181 4 28 22L39 18L4 21L16 17Z"
            /></svg
        ></em>
      </h1>
      <p>
        Wood-fired pizza, smoky braai and sticky BBQ ribs.<br />Born in
        Vezubuhle, served with love.
      </p>
      <div class="actions">
        <RouterLink class="btn" to="/menu">View Menu</RouterLink
        ><RouterLink class="btn outline" to="/about">Our Story</RouterLink>
      </div>
      <div class="slider">
        <b aria-live="polite">{{ slides[slide][1] }}</b
        ><button
          v-for="i in [0, 1, 2]"
          :key="i"
          :aria-label="'Show ' + slides[i][1]"
          :aria-pressed="i === slide"
          @click="slide = i"
        ></button>
      </div>
    </div>
  </section>
  <section class="wrap section">
    <div class="row title">
      <h2>Special Deals</h2>
      <RouterLink to="/menu"><u>View Full Menu</u></RouterLink>
    </div>
    <Dishes :items="deals" />
  </section>
</template>
