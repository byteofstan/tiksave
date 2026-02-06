<template>
    <section class="faq-section mt-5">
      <h2 class="display-4 mb-4">Frequently Asked Questions</h2>
      <div v-for="(faq, index) in faqs" :key="index" class="faq-item">
        <button 
          @click="$emit('toggleAnswer', index)" 
          class="faq-question btn btn-dark w-100 text-left text-white d-flex justify-content-between align-items-center">
          <span>{{ faq.question }}</span>
          <span :class="{'rotate-90': faq.open}" class="fas fa-chevron-right"></span>
        </button>
        <div v-if="faq.open" class="faq-answer p-3 bg-secondary rounded mb-3">
          <p>{{ faq.answer }}</p>
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  defineProps({
    faqs: {
      type: Array,
      required: true
    }
  });
  </script>
  
  <style scoped>
  .btn {
    background-color: #424649;
  }
  .faq-section {
    max-width: 700px;
    margin: 0 auto;
  }
  .faq-item {
    margin-bottom: 1rem;
  }
  .faq-question {
    font-size: 1.25rem;
    padding: 15px;
    cursor: pointer;
    border-radius: 8px;
  }
  .faq-question:hover {
    background-color: #444;
  }
  .faq-answer {
    background-color: #222;
    color: #ccc;
    border-radius: 8px;
  }
  </style>
  