<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">
        How to Save TikTok Videos Without App
      </h1>
      <p class="text-center">
        Save TikTok videos without installing any app. Fast, free, and works on all devices!
      </p>

      <div class="input-group mb-5 w-100" style="max-width: 500px;">
        <input
          v-model="videoUrl"
          type="text"
          class="form-control bg-secondary text-white border-0"
          placeholder="Paste TikTok Link Here"
          aria-label="TikTok Link"
        />
        <button @click="fetchVideoData" class="btn btn-pink text-white">
          Download
        </button>
      </div>

      <div v-if="loading" class="d-flex justify-content-center align-items-center">
        <div class="spinner-border text-pink" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
      </div>

      <div
        v-if="videoData"
        class="card shadow-lg text-white"
        style="border-radius: 12px; max-width: 700px; background-color: #2a2a2a;"
      >
        <div class="d-flex flex-row align-items-center p-3 border-bottom border-secondary">
          <img
            :src="videoData.image"
            alt="User Profile"
            class="rounded-circle me-3"
            style="width: 60px; height: 60px;"
          />
          <div>
            <p class="mb-0 text small" style="font-style: italic;">
              @{{ videoData.username || 'tiktok_user' }}
            </p>
            <h6 class="mb-0 fw-bold">{{ videoData.full_name }}</h6>
          </div>
        </div>

        <AdComponent backgroundColor="rgb(42, 42, 42)" />

        <div class="d-flex flex-column p-3 text-center">
          <button
            :disabled="isDownloading"
            @click="downloadVideo(videoData.video_url, 1)"
            class="btn btn-pink mb-2 text-white"
          >
            {{ isDownloading && downloadingButton === 1 ? 'Downloading...' : 'Download Without Watermark' }}
          </button>
          <button
            :disabled="isDownloading"
            @click="openModal(videoData.video_url)"
            class="btn btn-pink mb-2 text-white"
          >
            {{ isDownloading && downloadingButton === 2 ? 'Downloading...' : 'Download Without Watermark HD' }}
          </button>
          <a href="/" class="btn btn-pink text-white">Download Another Video</a>
        </div>
      </div>

      <section class="content-section mt-5" style="text-align:left;">
        <h2 class="display-6 mb-4">Save TikTok Videos Without App</h2>
        <p class="lead">
          Download TikTok videos directly from your browser—no installation required. 
          Our online TikTok downloader is fast, safe, and works seamlessly on mobile, tablet, or PC.
        </p>

        <h3 class="mt-4">Why Use Our Online TikTok Downloader?</h3>
        <ul>
          <li><strong>No App Required:</strong> Save videos directly from your browser.</li>
          <li><strong>No Watermarks:</strong> Download clean, watermark-free videos.</li>
          <li><strong>Unlimited Downloads:</strong> Save as many TikToks as you want—completely free.</li>
        </ul>

        <h3 class="mt-4">How to Save TikTok Videos Without App</h3>
        <ol>
          <li>Copy the TikTok video link from the app or website.</li>
          <li>Paste the link into the downloader box above.</li>
          <li>Click <strong>Download</strong> and save your video instantly.</li>
        </ol>
      </section>

      <div v-if="showModal" class="modal-overlay">
        <div class="modal-content">
          <AdComponent2 backgroundColor="#1e1e1e" />
          <p v-if="countdown > 0" class="text-center fw-bold my-3">
            Your download will start in {{ countdown }}...
          </p>
          <p v-else class="text-center fw-bold my-3 text-success">
            Downloading...
          </p>
          <a href="/" class="text-center fw-bold my-3 text-info">
            Download Another Video
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useHead } from "@unhead/vue";
import AdComponent from '~~/components/Ads/50x250ads.vue';
import AdComponent2 from '~~/components/Ads/250x300ads.vue';

const videoUrl = ref("");
const videoData = ref(null);
const loading = ref(false);
const isDownloading = ref(false);
const downloadingButton = ref(null);
const showModal = ref(false);
const countdown = ref(10);
let modalTimeout;

useHead({
  title: "Save TikTok Videos Without App - Free Online Downloader",
  meta: [
    {
      name: "description",
      content:
        "Save TikTok videos without installing any app. Download TikTok videos online for free, in HD, and without watermark on any device.",
    },
    {
      name: "keywords",
      content:
        "Save TikTok videos, download TikTok online, no app TikTok downloader, free TikTok downloader, TikTok HD video download, save TikTok without watermark",
    },
    { name: "robots", content: "index, follow" },
    { property: "og:title", content: "How to Save TikTok Videos Without App" },
    {
      property: "og:description",
      content:
        "Use our free online TikTok downloader to save TikTok videos without watermark and without any app—fast, free, and easy to use.",
    },
    { property: "og:image", content: "https://www.tiksave.one/tiksave.jpeg" },
    { property: "og:url", content: "https://www.tiksave.one/save-tiktok-videos-without-app" },
    { name: "twitter:card", content: "summary_large_image" },
    { name: "twitter:title", content: "Save TikTok Videos Without App - Free Online Downloader" },
    {
      name: "twitter:description",
      content:
        "Download TikTok videos without any app or watermark. Use our fast and free TikTok video downloader on any device.",
    },
    { name: "twitter:image", content: "https://www.tiksave.one/tiksave.jpeg" },
  ],
});

const fetchVideoData = async () => {
  if (!videoUrl.value) {
    alert("Please enter a TikTok URL");
    return;
  }

  loading.value = true;

  try {
    const response = await fetch("https://dl.tikvid.xyz/api/tiktok", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ link: videoUrl.value }),
    });

    const data = await response.json();

    if (response.ok) {
      videoData.value = data;
    } else {
      alert("Error fetching video data");
      videoData.value = null;
    }
  } catch (error) {
    alert("Failed to fetch video data");
  } finally {
    loading.value = false;
  }
};

const openModal = (downloadUrl) => {
  showModal.value = true;
  countdown.value = 10;

  modalTimeout = setInterval(() => {
    countdown.value -= 1;
    if (countdown.value === 0) {
      clearInterval(modalTimeout);
      downloadVideo(downloadUrl);
    }
  }, 1000);
};

const downloadVideo = async (videoUrl, buttonId = null) => {
  if (buttonId) {
    isDownloading.value = true;
    downloadingButton.value = buttonId;
  }

  const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
  const fileName = `tiksave.one_${uniqueId}_no_app_${Date.now()}.mp4`;
  const response = await fetch(videoUrl);
  const blob = await response.blob();
  const url = URL.createObjectURL(blob);

  const a = document.createElement("a");
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);

  if (buttonId) {
    isDownloading.value = false;
    downloadingButton.value = null;
  }
};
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

.btn {
  background-color: #444 !important;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

.modal-content {
  background-color: #1e1e1e;
  padding: 20px;
  border-radius: 12px;
  text-align: center;
  color: #fff;
}
</style>
