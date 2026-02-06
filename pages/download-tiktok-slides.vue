<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">
        TikTok Slides Downloader
      </h1>
      <p class="text-center">
        Download TikTok slides without watermarks. Fast, free, and works on all devices!
      </p>

      <!-- Input -->
      <div class="input-group mb-5 w-100" style="max-width: 500px;">
        <input
          v-model="videoUrl"
          type="text"
          class="form-control bg-secondary text-white border-0"
          placeholder="Paste TikTok Slide Link Here"
          aria-label="TikTok Link"
        />
        <button @click="fetchSlideData" class="btn btn-soft text-white d-flex align-items-center">
          <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          Download Slides
        </button>
      </div>

      <!-- Loading Spinner -->
      <div v-if="loading" class="d-flex justify-content-center align-items-center mb-3">
        <div class="spinner-border text-soft" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
      </div>

      <!-- Slide Card -->
      <div
        v-if="slideData"
        class="card shadow-lg text-white"
        style="border-radius: 12px; max-width: 700px; background-color: #2a2a2a;"
      >
        <!-- Header -->
        <div class="d-flex flex-row align-items-center p-3 border-bottom border-secondary">
          <!-- <img :src="slideData.image" alt="User Profile" class="rounded-circle me-3" style="width: 60px; height: 60px;" /> -->
          <div>
            <h5 class="fw-bold mb-2">{{ slideData.title }}</h5>
            <p class="photo-caption small">{{ slideData.caption }}</p>
          </div>
        </div>

        <!-- Grid of Slides -->
        <div class="p-3 text-center">
          <div class="d-flex flex-wrap justify-content-center gap-3 mb-3">
            <div
              v-for="(slide, index) in slideData.slides"
              :key="index"
              class="photo-item d-flex flex-column align-items-center"
            >
              <img
                :src="slide"
                alt="Slide"
                class="img-thumbnail"
                style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;"
              />
              <button
                class="btn btn-sm btn-soft text-white mt-2 d-flex align-items-center justify-content-center"
                style="padding: 5px 10px;"
                :disabled="loadingIndex === index"
                @click="downloadSingleSlide(slide, index)"
              >
                <template v-if="loadingIndex === index">
                  <svg class="icon icon-spinner me-1" viewBox="0 0 50 50" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="25" cy="25" r="20" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-dasharray="80" stroke-dashoffset="60"></circle>
                  </svg>
                  Loading...
                </template>
                <template v-else>
                  <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  </svg>
                  Download
                </template>
              </button>
            </div>
          </div>

          <!-- Download All Buttons -->
          <div class="download-buttons d-flex flex-wrap justify-content-center gap-3 mt-3">
            <button
              :disabled="isDownloading"
              @click="downloadAllSlides"
              class="btn btn-soft text-white d-flex align-items-center"
            >
              <template v-if="isDownloading">
                <svg class="icon icon-spinner me-1" viewBox="0 0 50 50" xmlns="http://www.w3.org/2000/svg">
                  <circle cx="25" cy="25" r="20" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-dasharray="80" stroke-dashoffset="60"></circle>
                </svg>
                Downloading...
              </template>
              <template v-else>
                <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                Download All Slides
              </template>
            </button>

            <a href="/" class="btn btn-soft text-white d-flex align-items-center">
              <svg class="icon icon-refresh me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M21 12a9 9 0 10-3 6.7" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M21 3v6h-6" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              Download Another
            </a>
          </div>
        </div>
      </div>

      <SlidesContentSection />
      <SlidesFAQSection />
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useHead } from "@unhead/vue";
import SlidesContentSection from "~/components/SlidesContentSection.vue";
import SlidesFAQSection from "~/components/SlidesFAQSection.vue";

const videoUrl = ref("");
const slideData = ref(null);
const loading = ref(false);
const loadingIndex = ref(null);
const isDownloading = ref(false);

useHead({
  title: "TikTok Slides Downloader - Download Without Watermark",
  meta: [
    { name: "description", content: "Download TikTok slides without watermark. Fast and works on all devices." },
    { property: "og:title", content: "TikTok Slides Downloader" },
    { property: "og:description", content: "Download TikTok slides without watermark. Fast and works on all devices." },
  ],
});

const fetchSlideData = async () => {
  if (!videoUrl.value) {
    alert("Please enter a TikTok URL");
    return;
  }

  loading.value = true;
  slideData.value = null;

  try {
    const response = await fetch("https://dl.tikvid.xyz/api/tiktok/photos", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ link: videoUrl.value }),
    });

    const data = await response.json();
    if (response.ok && data.images?.length) {
      slideData.value = {
        slides: data.images,
        username: data.author?.unique_id || "Unknown",
        full_name: data.author?.nickname || "TikTok User",
        image: data.author?.avatar || "https://www.tiksave.one/default-avatar.png",
      };
    } else {
      alert("No slides found. Please check the TikTok link.");
    }
  } catch {
    alert("Failed to fetch slide data");
  } finally {
    loading.value = false;
  }
};

const downloadSingleSlide = async (imageUrl, index) => {
  loadingIndex.value = index;
  try {
    const response = await fetch(imageUrl);
    const blob = await response.blob();
    const url = URL.createObjectURL(blob);
    const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
    const a = document.createElement("a");
    a.href = url;
    a.download = `tiksave.one_${uniqueId}_slide_${i + 1}_${Date.now()}.jpeg`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  } catch {
    alert(`Failed to download slide ${index + 1}`);
  } finally {
    loadingIndex.value = null;
  }
};

const downloadAllSlides = async () => {
  if (!slideData.value?.slides?.length) return;
  isDownloading.value = true;

  for (let i = 0; i < slideData.value.slides.length; i++) {
    const imageUrl = slideData.value.slides[i];
    try {
      const response = await fetch(imageUrl);
      const blob = await response.blob();
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `tiksave.one_slide_${i + 1}.jpeg`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    } catch {
      alert(`Failed to download slide ${i + 1}`);
    }
  }

  isDownloading.value = false;
};
</script>

<style scoped>
.bg-dark {
  background-color: #1e1e1e;
}
.text-soft {
  color: #c96b54;
}
.btn-soft {
  background-color: #c96b54;
  border: none;
  color: #ffffff !important;
  transition: background-color .12s ease;
}
.btn-soft:hover:not(:disabled) {
  background-color: #b55f4b;
}
.card {
  background-color: #2a2a2a;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
}
.spinner-border.text-soft {
  color: #c96b54 !important;
}
.photo-item {
  text-align: center;
}
.icon {
  width: 16px;
  height: 16px;
  display: inline-block;
}
.icon-spinner {
  width: 14px;
  height: 14px;
  animation: spin 0.9s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.download-buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}
.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
.img-thumbnail {
  border: 1px solid #444;
}
</style>
