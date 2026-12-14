<script setup>
import { computed } from "vue";
import { useRoute } from "vue-router";
import { menuItems } from "../menu-items";
import Dishes from "../components/Dishes.vue";
const route = useRoute(),
  filters = {
    all: "All",
    pizza: "Pizza",
    bbq: "BBQ",
    "special-deal": "Special Deals",
  };
const category = computed(() =>
  Object.hasOwn(filters, route.query.category) ? route.query.category : "all",
);
const list = computed(() =>
  menuItems.items.filter(
    (i) => category.value === "all" || i.category === category.value,
  ),
);
const pages = computed(() => Math.ceil(list.value.length / 6));
const page = computed(() =>
  Math.max(1, Math.min(pages.value, parseInt(route.query.page) || 1)),
);
</script>
<template>
  <section class="wrap section">
    <h2>Our Menu</h2>
    <div class="filters">
      <RouterLink
        v-for="(name, key) in filters"
        :key="key"
        :class="{ active: key === category }"
        :to="{ query: { category: key } }"
        >{{ name }}</RouterLink
      >
    </div>
    <Dishes :items="list.slice((page - 1) * 6, page * 6)" />
    <div v-if="pages > 1" class="filters pages" aria-label="Menu pages">
      <RouterLink
        v-for="n in pages"
        :key="n"
        :aria-current="page === n ? 'page' : undefined"
        :class="{ active: page === n }"
        :to="{ query: { category, page: n } }"
        >{{ n }}</RouterLink
      >
    </div>
  </section>
</template>
