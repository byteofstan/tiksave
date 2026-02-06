<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">
        TikTok Video Downloader Without Watermark
      </h1>
      <p class="text-center">
        Download Tiktok Videos Without Watermark. Free and Fast on All devices
      </p>

      <div class="input-group mb-5 w-100" style="max-width: 500px;">
        <input
          v-model="videoUrl"
          type="text"
          class="form-control bg-secondary text-white border-0"
          placeholder="Tiktok Link or URL"
          aria-label="Tiktok Link"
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

      <div v-if="videoData" class="card shadow-lg text-white" style="border-radius: 12px; max-width: 700px; background-color: #2a2a2a;">
        <div class="d-flex flex-row align-items-center p-3 border-bottom border-secondary">
          <img :src="videoData.image" alt="User Profile" class="rounded-circle me-3" style="width: 60px; height: 60px;" />
          <div>
            <p class="mb-0 text small" style="font-style: italic;">
              @{{ videoData.username || 'tiktok' }}
            </p>
            <h6 class="mb-0 fw-bold">{{ videoData.full_name }}</h6>
          </div>
        </div>
        <AdComponent backgroundColor="rgb(42, 42, 42)" />

        <div class="d-flex flex-column p-3 text-center">
          <button 
            :disabled="isDownloading" 
            @click="downloadVideo(videoData.video_url, 1)" 
            class="btn btn-pink mb-2 text-white">
            {{ isDownloading && downloadingButton === 1 ? 'Downloading...' : 'Download Without Watermark' }}
          </button>
          <button 
            :disabled="isDownloading" 
            @click="openModal(videoData.video_url)" 
            class="btn btn-pink mb-2 text-white">
            {{ isDownloading && downloadingButton === 2 ? 'Downloading...' : 'Download Without Watermark HD' }}
          </button>
          <a href="/" class="btn btn-pink text-white">Download Another Video</a>
        </div>
      </div>

      <ContentSection />
      <RecentBlog />
      <FaqSection :faqs="faqs" @toggleAnswer="toggleAnswer" />

      <div v-if="showModal" class="modal-overlay">
        <div class="modal-content">
          <AdComponent2 backgroundColor="#1e1e1e" />
          <div v-if="countdown > 0">
            <p class="text-center fw-bold my-3">Your download will start in {{ countdown }}...</p>
            <div class="progress my-3" style="height: 10px;">
              <div 
                class="progress-bar bg-pink" 
                role="progressbar" 
                :style="{ width: `${(10 - countdown) * 10}%` }"
                :aria-valuenow="(10 - countdown) * 10"
                aria-valuemin="0" 
                aria-valuemax="100">
              </div>
            </div>
          </div>
          <div v-else>
            <p class="text-center fw-bold my-3 text-success">Starting download...</p>
            <div class="spinner-border text-pink" role="status">
              <span class="visually-hidden">Downloading...</span>
            </div>
          </div>
          <a href="/" class="text-center fw-bold my-3 text-info d-block">Download Another Video</a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useHead } from "@unhead/vue";
import ContentSection from "@/components/ContentSection.vue";
import FaqSection from "@/components/FaqSection.vue";
import RecentBlog from "@/components/blog/RecentBlog.vue";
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

const faqs = ref([
  {
    question: "How can I download TikTok videos without a watermark?",
    answer: "You can use TikSave.one to download TikTok videos without watermarks. Simply copy the video's link, paste it into TikSave.one, and download the video.",
    open: false
  },
  {
    question: "Is it legal to download TikTok videos without the watermark?",
    answer: "Downloading videos without the creator's permission may violate TikTok's terms of service and copyright laws. Always ensure you have the necessary rights or permissions before downloading and sharing content.",
    open: false
  },
  {
    question: "Do I need to install any software to download TikTok videos without watermarks?",
    answer: "No, TikSave.one allows you to download TikTok videos without watermarks directly through your browser, without the need for additional software.",
    open: false
  },
  {
    question: "Can I download TikTok videos without watermarks on my smartphone?",
    answer: "Yes, TikSave.one has a mobile-friendly website, making it easy to download TikTok videos without watermarks on your smartphone.",
    open: false
  },
  {
    question: "Will the video quality be affected when downloading without a watermark?",
    answer: "TikSave.one ensures that the original video quality is maintained. However, it's advisable to check the downloaded video's resolution to ensure it meets your expectations.",
    open: false
  },
  {
    question: "Are there any limitations on the number of TikTok videos I can download?",
    answer: "TikSave.one offers unlimited downloads for all users, so you can download as many videos as you like.",
    open: false
  },
  {
    question: "Can I download TikTok videos without watermarks on a computer?",
    answer: "Yes, TikSave.one works perfectly on desktop browsers, allowing you to download TikTok videos without watermarks on your computer.",
    open: false
  },
  {
    question: "Do these downloaders work for private TikTok videos?",
    answer: "TikSave.one can only access and download public videos. Private videos are restricted and cannot be downloaded without proper authorization.",
    open: false
  },
  {
    question: "Is it safe to use TikSave.one for downloading TikTok videos?",
    answer: "Yes, TikSave.one is a secure and trusted platform. Ensure you use a secure internet connection to avoid any risks while downloading videos.",
    open: false
  },
  {
    question: "Can I remove the watermark from a TikTok video after downloading it?",
    answer: "Removing watermarks from videos without permission is not recommended, as it may infringe on copyright laws. It's best to use TikSave.one to download videos that are already free of watermarks.",
    open: false
  }
]);

useHead({
  title: 'TikTok Video Downloader - Download Without Watermark',
  meta: [
    { name: 'description', content: 'Easily download TikTok videos without watermark. Fast and works on all devices.' },
    { name: 'keywords', content: 'TikTok, video downloader, download without watermark, TikTok video, fast download, all devices, download HD video' },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: 'TikTok Video Downloader' },
    { property: 'og:description', content: 'Easily download TikTok videos without watermark. Fast and works on all devices.' },
    { property: 'og:image', content: 'https://www.tiksave.one/tiksave.jpeg' },
    { property: 'og:url', content: 'https://www.tiksave.one' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'TikTok Video Downloader - Download Without Watermark' },
    { name: 'twitter:description', content: 'Easily download TikTok videos without watermark. Fast and works on all devices.' },
    { name: 'twitter:image', content: 'https://www.tiksave.one/tiksave.jpeg' }
  ]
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

const toggleAnswer = (index) => {
  faqs.value[index].open = !faqs.value[index].open;
};

const openModal = (downloadUrl) => {
  showModal.value = true;
  countdown.value = 10;

  modalTimeout = setInterval(() => {
    countdown.value -= 1;
    if (countdown.value === 0) {
      clearInterval(modalTimeout);
      downloadVideo(downloadUrl).finally(() => {
        setTimeout(() => {
          showModal.value = false;
        }, 2000);
      });
    }
  }, 1000);
};

const downloadVideo = async (videoUrl, buttonId = null) => {
  if (buttonId) {
    isDownloading.value = true;
    downloadingButton.value = buttonId;
  }

  try {
    const videoTitle = videoData.value?.title || 
                      videoData.value?.full_name || 
                      videoData.value?.username || 
                      'video';
    
    const sanitizedTitle = videoTitle
      .replace(/[^a-zA-Z0-9\s]/g, '')
      .replace(/\s+/g, '-')
      .substring(0, 50);
    
    const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
    const finalTitle = `${uniqueId}_${sanitizedTitle}`;
    
    // Add domain parameter for backend tracking
    const downloadUrl = `https://dl.tikvid.xyz/api/download-video?url=${encodeURIComponent(videoUrl)}&title=${encodeURIComponent(finalTitle)}&domain=tiksave.one`;
    
    const a = document.createElement('a');
    a.href = downloadUrl;
    a.download = `tiksave.one_${uniqueId}_${sanitizedTitle}_${Date.now()}.mp4`;
    
    // Remove target='_blank' to download in same page
    document.body.appendChild(a);
    a.click();
    
    setTimeout(() => {
      document.body.removeChild(a);
      URL.revokeObjectURL(a.href);
    }, 100);

  } catch (error) {
    console.error('Download error:', error);
    
    // Fallback to direct download
    try {
      const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
      const fileName = `tiksave.one_${uniqueId}_${Date.now()}.mp4`;
      const response = await fetch(videoUrl, {
        headers: {
          'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36',
          'Referer': 'https://www.tiktok.com/',
        },
      });
      
      if (!response.ok) throw new Error('Failed to fetch video');
      
      const blob = await response.blob();
      const url = URL.createObjectURL(blob);

      const a = document.createElement('a');
      a.href = url;
      a.download = fileName;
      document.body.appendChild(a);
      a.click();
      
      setTimeout(() => {
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }, 100);
      
    } catch (fallbackError) {
      console.error('Fallback download failed:', fallbackError);
      alert('Download failed. Please try again.');
    }
    
  } finally {
    if (buttonId) {
      // Small delay to show "Downloading..." state
      setTimeout(() => {
        isDownloading.value = false;
        downloadingButton.value = null;
      }, 1000);
    }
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
  min-width: 300px;
}

.bg-pink {
  background-color: #ff4a01 !important;
}

.progress {
  background-color: #444;
  border-radius: 10px;
}

.progress-bar {
  border-radius: 10px;
  transition: width 1s linear;
}
</style>