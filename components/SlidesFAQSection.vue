<template>
    <section class="faq-section mt-5">
      <h2 class="display-4 mb-4">Frequently Asked Questions</h2>
      <div v-for="(faq, index) in faqs" :key="index" class="faq-item">
        <button 
          @click="toggleAnswer(index)" 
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
  import { ref } from 'vue';
  
  const faqs = ref([
  { question: "How do I download TikTok slides without a watermark?", answer: "Simply paste the TikTok video URL into the input box above, and click 'Download Slides'. The slides will be processed without any watermark.", open: false },
  { question: "Is this downloader free to use?", answer: "Yes, Tiksave.one is completely free to use. You can download as many slides as you like.", open: false },
  { question: "Can I download individual photos from a TikTok slideshow?", answer: "Yes, Tiksave.one allows you to download individual photos from TikTok slideshows.", open: false },
  { question: "Does Tiksave.one remove watermarks from downloaded slideshows?", answer: "Yes, Tiksave.one removes watermarks from the downloaded slideshows.", open: false },
  { question: "Is Tiksave.one available on both iOS and Android devices?", answer: "Yes, Tiksave.one is compatible with both iOS and Android devices.", open: false },
  { question: "How do I get the download link for a TikTok slideshow?", answer: "Open the TikTok app, go to the slideshow, click on the Share button, and choose Copy Link.", open: false },
  { question: "Where are TikTok slides saved after downloading?", answer: "Downloaded slides are usually saved in the default folder set by your browser.", open: false },
  { question: "Does Tiksave.one store downloaded slides or keep copies of them?", answer: "No, Tiksave.one does not store downloaded slides or keep copies of them.", open: false },
  { question: "Can I download TikTok slides without installing any software?", answer: "Yes, Tiksave.one allows you to download slides without installing any software.", open: false },
  { question: "How do I download TikTok photos?", answer: "Open the TikTok app, go to the photo post, click on the Share button, and choose Save photo.", open: false }
]);

  
  const toggleAnswer = (index) => {
    faqs.value[index].open = !faqs.value[index].open;
  };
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
  
  .fas {
    transition: transform 0.3s ease;
  }
  
  .rotate-90 {
    transform: rotate(90deg);
  }
  </style>
  