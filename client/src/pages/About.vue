<script setup>
const teamMembers = [
  { name: "Khutso Shabangu", role: "Owner" },
  { name: "Raymond Phahlamohlaka", role: "Owner" },
  { name: "Samantha Phahlamohlaka", role: "Manager" },
  { name: "Nothando Mnguni", role: "Executive Chef" },
  { name: "France Ngwenya", role: "Junior Chef" },
];
</script>

<template>
  <section class="wrap section split">
    <div>
      <h2>Our Story</h2>
      <p>
        K-Flava began in Vezubuhle with a wood-fired oven and a braai stand.
        Today, neighbours gather at Phola Mall for pizza, ribs and chicken with
        pap and gravy.
      </p>
      <h3>Meet the team</h3>
      <p v-for="person in teamMembers" :key="person.name">
        {{ person.name }} · {{ person.role }}
      </p>
    </div>
    <img
      src="../assets/images/about-image-background.jpg"
      alt="Cooking over the grill"
    />
    <div>
      <h3>Good to know</h3>
      <details>
        <summary>Do you deliver?</summary>
        <p>
          We deliver within 15 km. Fees depend on distance, with free delivery
          on orders over R300.
        </p>
      </details>
      <details>
        <summary>Is your meat halal?</summary>
        <p>All our meat is halal certified.</p>
      </details>
      <details>
        <summary>Can I customise my order?</summary>
        <p>Ask us to add or remove ingredients when you order.</p>
      </details>
      <details>
        <summary>Do you cater for events?</summary>
        <p>
          We offer platters for weddings, parties and corporate events. Contact
          us for a quote.
        </p>
      </details>
    </div>
    <div>
      <p>
        “I love the food and the vibes of that place. Good place to chill with
        friends.”
      </p>
      <b>Noma Mgidi</b>
    </div>
  </section>
</template>
