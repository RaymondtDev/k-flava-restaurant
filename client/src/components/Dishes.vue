<script setup>
import { inject } from "vue";
defineProps(["items"]);
const add = inject("add");
</script>
<template>
  <div class="grid">
    <article v-for="dish in items" :key="dish.name">
      <img
        v-if="dish.category === 'special-deal'"
        :src="dish.thumbnail"
        :alt="dish.name"
      />
      <div class="inside">
        <h3>{{ dish.name }}</h3>
        <p>{{ dish.description }}</p>
        <div class="row">
          <strong>R{{ dish.price.toFixed(2) }}</strong
          ><button
            class="btn"
            @click="add(dish)"
            :aria-label="'Add ' + dish.name"
          >
            + Add
          </button>
        </div>
      </div>
    </article>
  </div>
</template>
