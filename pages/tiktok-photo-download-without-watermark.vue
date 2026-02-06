<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">
        TikTok Photo Download Without Watermark
      </h1>
      <p class="text-center">
        Download TikTok photos and slideshows without watermarks. Fast, free, and works on all devices!
      </p>

      <div class="input-group mb-5 w-100" style="max-width: 500px;">
        <input
          v-model="photoUrl"
          type="text"
          class="form-control bg-secondary text-white border-0"
          placeholder="Paste TikTok Photo Link Here"
          aria-label="TikTok Link"
        />
        <button @click="fetchPhotoData" class="btn btn-soft text-white">
          <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
            <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          Download
        </button>
      </div>

      <div v-if="loading" class="d-flex justify-content-center align-items-center mb-3">
        <div class="spinner-border text-soft" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
      </div>

      <div
        v-if="photoData"
        class="card shadow-lg text-white"
        style="border-radius: 12px; max-width: 700px; background-color: #2a2a2a;"
      >
        <div class="p-3 border-bottom border-secondary text-center">
          <h5 class="fw-bold mb-2">{{ photoData.title }}</h5>
          <p class="photo-caption small">{{ photoData.caption }}</p>
        </div>

        <AdComponent backgroundColor="rgb(42, 42, 42)" />

        <div class="p-3 text-center">
          <div class="d-flex flex-wrap justify-content-center gap-3 mb-3">
            <div
              v-for="(img, index) in photoData.images"
              :key="index"
              class="photo-item d-flex flex-column align-items-center"
            >
              <img
                :src="img"
                alt="TikTok Photo"
                class="img-thumbnail"
                style="width: 150px; height: 150px; object-fit: cover; border-radius: 8px;"
              />
              <button
                class="btn btn-sm btn-soft text-white mt-2 d-flex align-items-center"
                @click="downloadSinglePhoto(img, index)"
                :disabled="loadingIndex === index"
              >
                <template v-if="loadingIndex === index">
                  <svg class="icon icon-spinner me-1" viewBox="0 0 50 50" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                    <circle cx="25" cy="25" r="20" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-dasharray="80" stroke-dashoffset="60"></circle>
                  </svg>
                  Loading
                </template>
                <template v-else>
                  <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                    <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  </svg>
                  Download
                </template>
              </button>
            </div>
          </div>

          <div class="download-buttons d-flex flex-wrap justify-content-center gap-3">
            <button
              :disabled="isDownloading"
              @click="downloadAllPhotos"
              class="btn btn-soft text-white d-flex align-items-center"
            >
              <template v-if="isDownloading">
                <svg class="icon icon-spinner me-1" viewBox="0 0 50 50" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                  <circle cx="25" cy="25" r="20" fill="none" stroke="currentColor" stroke-width="4" stroke-linecap="round" stroke-dasharray="80" stroke-dashoffset="60"></circle>
                </svg>
                Downloading...
              </template>
              <template v-else>
                <svg class="icon icon-download me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                  <path d="M12 3v13" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M8 11l4 4 4-4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                  <path d="M21 21H3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                Download All Photos
              </template>
            </button>

            <a href="/" class="btn btn-soft text-white d-flex align-items-center">
              <svg class="icon icon-refresh me-1" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
                <path d="M21 12a9 9 0 10-3 6.7" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
                <path d="M21 3v6h-6" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              Download Another
            </a>
          </div>
        </div>
      </div>

      <section class="content-section mt-5" style="text-align:left;">
        <h2 class="display-6 mb-4">Download TikTok Photos Without Watermark</h2>
        <p class="lead">
          Save TikTok photos without watermarks using our easy-to-use downloader. Perfect for saving slideshows or single images from TikTok.
        </p>
        <h3 class="mt-4">Why Remove Watermarks?</h3>
        <ul>
          <li><strong>Clean Photos:</strong> Remove distracting TikTok logos.</li>
          <li><strong>Professional Use:</strong> Perfect for reposting or editing photos.</li>
          <li><strong>High-Quality Downloads:</strong> Save photos in the best resolution.</li>
        </ul>
        <h3 class="mt-4">Steps to Download TikTok Photos Without Watermark</h3>
        <ol>
          <li>Copy the TikTok photo link from the app.</li>
          <li>Paste the link into our downloader above.</li>
          <li>Click "Download" and save your photo without a watermark.</li>
        </ol>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useHead } from "@unhead/vue";
import AdComponent from '~~/components/Ads/50x250ads.vue';

const photoUrl = ref("");
const photoData = ref(null);
const loading = ref(false);
const isDownloading = ref(false);
const loadingIndex = ref(null);

useHead({
  title: 'TikTok Photo Downloader - Download Without Watermark',
  meta: [
    { name: 'description', content: 'Easily download TikTok photos and slideshows without watermark. Fast and works on all devices.' },
    { name: 'keywords', content: 'TikTok, photo downloader, slideshow, download without watermark, TikTok photo, fast download, HD photos' },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: 'TikTok Photo Downloader' },
    { property: 'og:description', content: 'Easily download TikTok photos and slideshows without watermark. Fast and works on all devices.' },
    { property: 'og:image', content: 'https://www.tiksave.one/tiksave.jpeg' },
    { property: 'og:url', content: 'https://www.tiksave.one' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'TikTok Photo Downloader - Download Without Watermark' },
    { name: 'twitter:description', content: 'Easily download TikTok photos and slideshows without watermark. Fast and works on all devices.' },
    { name: 'twitter:image', content: 'https://www.tiksave.one/tiksave.jpeg' }
  ]
});

const fetchPhotoData = async () => {
  if (!photoUrl.value) {
    alert("Please enter a TikTok URL");
    return;
  }
  loading.value = true;
  photoData.value = null;
  try {
    const response = await fetch("https://dl.tikvid.xyz/api/tiktok/photos", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ link: photoUrl.value }),
    });
    const data = await response.json();
    if (response.ok && data.images?.length) {
      photoData.value = data;
    } else {
      alert("No photos found. Please check the TikTok link.");
    }
  } catch {
    alert("Failed to fetch photo data");
  } finally {
    loading.value = false;
  }
};

const downloadSinglePhoto = async (imageUrl, index) => {
  loadingIndex.value = index;
  try {
    const response = await fetch(imageUrl);
    const blob = await response.blob();
    const url = URL.createObjectURL(blob);
    const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
    const a = document.createElement("a");
    a.href = url;
    a.download = `tiksave.one_${uniqueId}_photo_${i + 1}_${Date.now()}.jpeg`;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  } catch {
    alert(`Failed to download image ${index + 1}`);
  } finally {
    loadingIndex.value = null;
  }
};

const downloadAllPhotos = async () => {
  if (!photoData.value?.images?.length) return;
  isDownloading.value = true;
  for (let i = 0; i < photoData.value.images.length; i++) {
    const imageUrl = photoData.value.images[i];
    try {
      const response = await fetch(imageUrl);
      const blob = await response.blob();
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `tiksave.one_photo_${i + 1}.jpeg`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    } catch {
      alert(`Failed to download image ${i + 1}`);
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
.input-group .form-control {
  border-radius: 0.25rem 0 0 0.25rem;
}
.card {
  color: #f1f1f1;
  background-color: #2a2a2a;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
}
.img-thumbnail {
  border: 1px solid #444;
}
.spinner-border.text-soft {
  color: #c96b54 !important;
}
.download-buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin-top: 1rem;
}
.photo-caption {
  color: #f0f0f0 !important;
  font-style: italic;
}
.photo-item {
  text-align: center;
}
.icon {
  width: 16px;
  height: 16px;
  display: inline-block;
}
.icon-download { width: 16px; height: 16px; }
.icon-refresh { width: 16px; height: 16px; }
.icon-spinner {
  width: 14px;
  height: 14px;
  animation: spin 0.9s linear infinite;
  display: inline-block;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}
.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>
