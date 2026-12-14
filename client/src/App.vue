<script setup>
import { ref, watch, computed, provide } from "vue";
import { useRoute } from "vue-router";
const route = useRoute(),
  open = ref(false),
  bag = ref([]),
  dialog = ref();
watch(
  () => route.path,
  () => (open.value = false),
);
const total = computed(() =>
  bag.value.reduce((s, i) => s + i.qty * i.price, 0),
);
const order = computed(
  () =>
    "https://wa.me/27661331990?text=" +
    encodeURIComponent(
      "Hi K-Flava! Can I order the following?\n" +
        bag.value.map((i) => i.qty + " × " + i.name).join("\n") +
        "\nSubtotal R" +
        total.value.toFixed(2),
    ),
);
function add(item) {
  const old = bag.value.find((i) => i.name === item.name);
  if (old) old.qty++;
  else bag.value.push({ ...item, qty: 1 });
  dialog.value.showModal();
}
provide("add", add);
</script>
<template>
  <header>
    <div class="wrap row">
      <RouterLink class="logo" to="/"
        ><img src="/flame.svg" alt="" />K-FLAVA</RouterLink
      >
      <nav :class="{ open }">
        <RouterLink
          v-for="(label, url) in {
            '/': 'Home',
            '/menu': 'Menu',
            '/about': 'About Us',
            '/contact': 'Contact',
          }"
          :key="url"
          :to="url"
          @click="open = false"
          >{{ label }}</RouterLink
        >
      </nav>
      <button class="btn" @click="dialog.showModal()">
        <svg
          width="21"
          height="21"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M4 8H20L21 22H3ZM8 11V6a4 4 0 018 0v5" /></svg
        >{{
          bag.length
            ? "Bag (" + bag.reduce((n, i) => n + i.qty, 0) + ")"
            : "Order Now"
        }}
      </button>
      <button
        class="toggle"
        aria-label="Navigation"
        :aria-expanded="open"
        @click="open = !open"
      >
        {{ open ? "×" : "☰" }}
      </button>
    </div>
  </header>
  <main><RouterView /></main>
  <footer>
    <div class="wrap row">
      <RouterLink class="logo" to="/"
        ><img src="/flame.svg" alt="" />K-FLAVA</RouterLink
      ><RouterLink to="/contact"
        >Shop 8, Entrance 2 · Phola Mall, KwaMhlanga</RouterLink
      ><a href="tel:+27661331990">066 133 1990</a>
    </div>
  </footer>
  <dialog ref="dialog" aria-label="Your order">
    <button class="close" aria-label="Close" @click="dialog.close()">×</button>
    <h2>Your order</h2>
    <p v-if="!bag.length">
      Choose a dish from the menu to start your WhatsApp order.
    </p>
    <div v-for="i in bag" :key="i.name" class="line">
      <b>{{ i.name }}</b>
      <div class="row">
        <button
          :aria-label="'Remove one ' + i.name"
          @click="--i.qty || bag.splice(bag.indexOf(i), 1)"
        >
          −</button
        >{{ i.qty
        }}<button :aria-label="'Add one ' + i.name" @click="i.qty++">+</button>
        R{{ (i.qty * i.price).toFixed(2) }}
      </div>
    </div>
    <template v-if="bag.length"
      ><h3>Subtotal R{{ total.toFixed(2) }}</h3>
      <p>
        Confirm availability and delivery or collection with the restaurant.
      </p>
      <a class="btn" :href="order" target="_blank" rel="noopener"
        >Continue to WhatsApp</a
      ></template
    >
    <p>
      <RouterLink @click="dialog.close()" to="/menu"
        ><u>{{ bag.length ? "Add more dishes" : "Browse menu" }}</u></RouterLink
      >
    </p>
  </dialog>
</template>
