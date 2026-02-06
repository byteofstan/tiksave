<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">TikTok Sound Downloader</h1>
      <p class="text-center">Download TikTok sounds without watermarks. Fast. All devices.</p>

      <div class="input-group mb-5 w-100" style="max-width: 500px;">
        <input
          v-model="videoUrl"
          type="text"
          class="form-control bg-secondary text-white border-0"
          placeholder="Tiktok Link or URL"
          aria-label="Tiktok Link"
        />
        <button @click="fetchSoundData" class="btn btn-pink text-white">
          Download Sound
        </button>
      </div>

      <div v-if="loading" class="d-flex justify-content-center align-items-center">
        <div class="spinner-border text-pink" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
      </div>

      <div v-if="soundData" class="card shadow-lg text-white" style="border-radius: 12px; max-width: 700px; background-color: #2a2a2a;">
        <div class="d-flex flex-row align-items-center p-3 border-bottom border-secondary">
          <img :src="soundData.image" alt="User Profile" class="rounded-circle me-3" style="width: 60px; height: 60px;" />
          <div>
            <p class="mb-0 text small" style="font-style: italic;">@{{ soundData.caption }}</p>
            <h6 class="mb-0 fw-bold">{{ soundData.title }}</h6>
          </div>
        </div>

        <div class="d-flex flex-column p-3 text-center">
          <button @click="downloadSound" class="btn btn-pink text-white">
            Download Sound (MP3)
          </button>
        </div>
      </div>

      <section class="content-section mt-5" style="text-align:left;">
        <h2 class="display-4 mb-4">About the TikTok Sound Downloader</h2>
        <p class="lead">
          Our TikTok Sound Downloader allows you to easily save TikTok sounds without watermarks. Download your favorite TikTok audio and enjoy it without any interruptions.
        </p>
        <p class="lead">
          This tool works on any device! Whether you're on a mobile phone, tablet, or computer, you can quickly download your favorite TikTok sounds.
        </p>
        <p>
          Simply paste the link of the TikTok video, and our service will provide you with the fastest download link for the sound.
        </p>
      </section>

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
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"
import { useHead } from "@unhead/vue"

const videoUrl = ref("")
const soundData = ref(null)
const loading = ref(false)

const faqs = ref([
  { question: "How do I download TikTok sounds without a watermark?", answer: "Simply paste the TikTok video URL into the input box above, and click 'Download Sound'. The sound will be processed without any watermark.", open: false },
  { question: "Is this downloader free to use?", answer: "Yes, this TikTok Sound Downloader is completely free to use. You can download as many sounds as you like.", open: false },
  { question: "Can I download the sound in MP3 format?", answer: "Yes, you can download the sound in MP3 format without any watermarks.", open: false },
  { question: "Does this work on all devices?", answer: "Yes, it works on mobile phones, tablets, and computers, so you can download TikTok sounds on any device.", open: false }
])

useHead({
  title: 'TikTok Sound Downloader - Download Without Watermark',
  meta: [
    { name: 'description', content: 'Easily download TikTok sounds without watermark. Fast and works on all devices.' },
    { name: 'keywords', content: 'TikTok, sound downloader, download without watermark, TikTok sound, download MP3, all devices' },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: 'TikTok Sound Downloader' },
    { property: 'og:description', content: 'Easily download TikTok sounds without watermark. Fast and works on all devices.' },
    { property: 'og:image', content: 'https://www.tiksave.one/images/social-preview.jpg' },
    { property: 'og:url', content: 'https://www.tiksave.one' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'TikTok Sound Downloader - Download Without Watermark' },
    { name: 'twitter:description', content: 'Easily download TikTok sounds without watermark. Fast and works on all devices.' },
    { name: 'twitter:image', content: 'https://www.tiksave.one/images/social-preview.jpg' }
  ]
})

const fetchSoundData = async () => {
  if (!videoUrl.value) {
    alert("Please enter a TikTok URL")
    return
  }
  loading.value = true
  try {
    const response = await fetch("https://dl.tikvid.xyz/api/tiktok", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ link: videoUrl.value }),
    })
    const data = await response.json()
    if (response.ok) {
      soundData.value = data
    } else {
      alert("Error fetching sound data")
      soundData.value = null
    }
  } catch (error) {
    console.error("Error fetching data:", error)
    alert("Failed to fetch sound data")
  } finally {
    loading.value = false
  }
}

const downloadSound = () => {
  if (!soundData.value || !soundData.value.mp3_url) {
    alert("No sound available for download")
    return
  }
  const url = soundData.value.mp3_url
  const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
  const filename = `tiksave.one_${uniqueId}_sound_${Date.now()}.mp3`
  const link = document.createElement('a')
  link.href = url
  link.download = filename
  link.click()
}

const toggleAnswer = (index) => {
  faqs.value[index].open = !faqs.value[index].open
}
</script>

<style scoped>
.bg-dark {
  background-color: #1e1e1e;
}
.text-pink {
  color: #ff4a01;
}
.btn-pink {
  background-color: #ff4a01;
  border: none;
}
.btn-pink:hover {
  background-color: #ff4a01;
}
.input-group .form-control {
  border-radius: 0.25rem 0 0 0.25rem;
}
.card {
  color: #f1f1f1;
  background-color: #2a2a2a;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
}
.card h6 {
  color: #ffffff;
}
.content-section {
  background-color: #333;
  color: #fff;
  padding: 40px 20px;
  border-radius: 12px;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
}
.content-section h2 {
  color: #ff4a01;
}
.btn {
  background-color: #444 !important;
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
