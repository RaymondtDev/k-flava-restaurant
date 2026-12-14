<script setup>
import { ref } from "vue";

const fullName = ref("");
const surname = ref("");
const email = ref("");
const phoneNumber = ref("");
const message = ref("");

const loading = ref(false);
const success = ref(false);
const error = ref("");

const submitData = async () => {
  const data = {
    name: fullName.value.trim(),
    surname: surname.value.trim(),
    email: email.value.trim(),
    number: phoneNumber.value.trim(),
    message: message.value.trim(),
  };

  loading.value = true;
  error.value = "";
  success.value = false;

  // console.log(data)

  try {
    const res = await fetch("/api/contact", {
      method: "POST",
      credentials: "include",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });

    if (
      res.ok &&
      res.headers.get("content-type")?.includes("application/json") &&
      (await res.json()).success
    ) {
      success.value = true;
      fullName.value = "";
      surname.value = "";
      email.value = "";
      phoneNumber.value = "";
      message.value = "";
    } else {
      error.value = "Failed to send message. Try again.";
    }
  } catch (error) {
    error.value = "Network error. Check your internet connection.";
  } finally {
    loading.value = false;
  }
};
const hosted = import.meta.env.VITE_STATIC_SITE === "true";
function openEmail() {
  location.href =
    "mailto:kflava@gmail.com?subject=K-Flava%20enquiry&body=" +
    encodeURIComponent(message.value);
}
</script>
<template>
  <section class="wrap section split">
    <div>
      <h2>Find Us</h2>
      <p>Shop 8, Entrance 2 · Phola Mall<br />KwaMhlanga 1022, Mpumalanga</p>
      <a
        class="btn"
        href="https://www.google.com/maps/search/?api=1&query=Phola+Mall+KwaMhlanga"
        >Get Directions</a
      >
      <h3>Opening hours</h3>
      <p>
        Monday – Thursday · 10:00 – 22:00<br />Friday – Saturday · 10:00 –
        23:00<br />Sunday · 11:00 – 21:00
      </p>
    </div>
    <div>
      <h2>Contact Us</h2>
      <p>
        <a href="tel:+27661331990">066 133 1990</a> ·
        <a href="https://wa.me/27661331990"><u>WhatsApp</u></a
        ><br /><a href="mailto:kflava@gmail.com">kflava@gmail.com</a>
      </p>
      <form @submit.prevent="hosted ? openEmail() : submitData()">
        <template v-if="!hosted"
          ><label>First name<input v-model="fullName" required /></label
          ><label>Surname<input v-model="surname" required /></label
          ><label>Email<input type="email" v-model="email" required /></label
          ><label
            >Phone<input
              type="tel"
              v-model="phoneNumber"
              required /></label></template
        ><label
          >Your message<textarea
            required
            v-model="message"
            rows="5"
          ></textarea></label
        ><button :disabled="loading" class="btn">
          {{
            hosted ? "Open Email App" : loading ? "Sending…" : "Send Message"
          }}
        </button>
        <p role="status">{{ success ? "Message sent." : error }}</p>
      </form>
    </div>
  </section>
</template>
