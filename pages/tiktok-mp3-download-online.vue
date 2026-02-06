<template>
    <div class="d-flex flex-column min-vh-100 bg-dark text-white">
      <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
        <h1 class="text-center display-3 fw-bold mb-4">
          TikTok MP3 Download Online
        </h1>
        <p class="text-center">
          Convert TikTok videos to MP3 and download audio files online. Fast, free, and easy!
        </p>
  
        <div class="input-group mb-5 w-100" style="max-width: 500px;">
          <input
            v-model="videoUrl"
            type="text"
            class="form-control bg-secondary text-white border-0"
            placeholder="Paste TikTok Link Here"
            aria-label="TikTok Link"
            @keyup.enter="fetchVideoData"
          />
          <button @click="fetchVideoData" class="btn btn-pink text-white" :disabled="loading">
            {{ loading ? 'Processing...' : 'Download' }}
          </button>
        </div>
  
        <div v-if="loading" class="d-flex justify-content-center align-items-center">
          <div class="spinner-border text-pink" role="status">
            <span class="visually-hidden">Loading...</span>
          </div>
        </div>

        <!-- Error Message -->
        <div v-if="errorMessage" class="alert alert-danger mt-3" style="max-width: 700px;">
          {{ errorMessage }}
        </div>
  
        <div v-if="videoData" class="card shadow-lg text-white mt-3" style="border-radius: 12px; max-width: 500px; background-color: #2a2a2a;">
          <div class="p-3 text-center border-bottom border-secondary">
            <img
              :src="videoData.image"
              alt="TikTok Thumbnail"
              class="rounded mb-3"
              style="width: 100%; max-height: 250px; object-fit: cover; border-radius: 12px;"
              @error="handleImageError"
            />
            <h5 class="fw-bold mb-1">{{ videoData.title || 'TikTok Video' }}</h5>
            <p class="small text-muted mb-0">{{ videoData.caption || 'No caption available' }}</p>
          </div>
  
          <div class="d-flex flex-column p-3 text-center">
            <button 
              @click="downloadSound"
              class="btn btn-pink text-white d-flex align-items-center justify-content-center gap-2"
              :disabled="isDownloading"
            >
              <i class="fas fa-download"></i>
              {{ isDownloading ? 'Downloading...' : 'Download MP3 Audio' }}
            </button>
            <button @click="resetForm" class="btn btn-outline-secondary text-white mt-3">
              <i class="fas fa-redo me-2"></i>Download Another Audio
            </button>
          </div>
        </div>
  
        <section class="content-section mt-5" style="text-align:left;">
          <h2 class="display-6 mb-4">Download TikTok MP3 Online</h2>
          <p class="lead">
            Convert TikTok videos to MP3 and download them as audio files. Perfect for saving music, sound effects, or voiceovers from TikTok.
          </p>
          <h3 class="mt-4">Why Download TikTok MP3?</h3>
          <ul>
            <li><strong>Save Audio:</strong> Download music or sound effects from TikTok.</li>
            <li><strong>High-Quality Audio:</strong> Enjoy clear, high-quality MP3 files.</li>
            <li><strong>Easy to Use:</strong> Convert and download in just a few clicks.</li>
          </ul>
          <h3 class="mt-4">Steps to Download TikTok MP3</h3>
          <ol>
            <li>Copy the TikTok video link from the app.</li>
            <li>Paste the link into our downloader above.</li>
            <li>Click "Download" and save the MP3 file.</li>
          </ol>
        </section>

        <!-- FAQ Section -->
        <section class="faq-section mt-5" style="max-width: 700px;">
          <h2 class="display-6 mb-4">Frequently Asked Questions</h2>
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
import { ref } from "vue";
import { useHead } from "@unhead/vue";

const videoUrl = ref("");
const videoData = ref(null);
const loading = ref(false);
const isDownloading = ref(false);
const errorMessage = ref("");

const faqs = ref([
  { 
    question: "How do I download TikTok audio as MP3?", 
    answer: "Simply paste the TikTok video URL into the input box above, and click 'Download'. The audio will be extracted and downloaded as MP3 format.", 
    open: false 
  },
  { 
    question: "Is this audio downloader free to use?", 
    answer: "Yes, this TikTok Audio Downloader is completely free to use. You can extract audio from as many TikTok videos as you like.", 
    open: false 
  },
  { 
    question: "What quality is the downloaded MP3?", 
    answer: "The audio is extracted in high quality, preserving the original sound quality from the TikTok video.", 
    open: false 
  },
  { 
    question: "Does this work on mobile devices?", 
    answer: "Yes, our downloader works on all devices including mobile phones, tablets, and computers.", 
    open: false 
  },
  { 
    question: "Can I download TikTok videos as well?", 
    answer: "This page is specifically for MP3 audio extraction. For video downloads, please visit our TikTok video downloader page.", 
    open: false 
  }
]);

useHead({
  title: 'TikTok MP3 Download Online - Convert TikTok Videos to MP3',
  meta: [
    { name: 'description', content: 'Convert TikTok videos to MP3 and download audio files online. Fast, free, and easy to use.' },
    { name: 'keywords', content: 'TikTok MP3 download, TikTok to MP3, TikTok audio download, download TikTok sound, TikTok music download' },
    { name: 'robots', content: 'index, follow' },
    { property: 'og:title', content: 'TikTok MP3 Download Online' },
    { property: 'og:description', content: 'Convert TikTok videos to MP3 and download audio files online. Fast, free, and easy to use.' },
    { property: 'og:image', content: 'https://www.tiksave.one/tiksave.jpeg' },
    { property: 'og:url', content: 'https://www.tiksave.one' },
    { name: 'twitter:card', content: 'summary_large_image' },
    { name: 'twitter:title', content: 'TikTok MP3 Download Online' },
    { name: 'twitter:description', content: 'Convert TikTok videos to MP3 and download audio files online. Fast, free, and easy to use.' },
    { name: 'twitter:image', content: 'https://www.tiksave.one/tiksave.jpeg' }
  ]
});

const resetForm = () => {
  videoUrl.value = "";
  videoData.value = null;
  errorMessage.value = "";
};

const handleImageError = (event) => {
  event.target.src = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='400' height='250' viewBox='0 0 400 250'%3E%3Crect width='400' height='250' fill='%23333'/%3E%3Ctext x='50%25' y='50%25' dominant-baseline='middle' text-anchor='middle' fill='%23fff' font-family='Arial, sans-serif' font-size='16'%3EThumbnail not available%3C/text%3E%3C/svg%3E";
};

const validateTikTokUrl = (url) => {
  const tiktokPatterns = [
    /^https?:\/\/(www\.)?tiktok\.com\/@[\w.-]+\/video\/\d+/,
    /^https?:\/\/vm\.tiktok\.com\/[\w.-]+\//,
    /^https?:\/\/vt\.tiktok\.com\/[\w.-]+\//,
    /^https?:\/\/(www\.)?tiktok\.com\/t\/[\w.-]+\//
  ];
  
  return tiktokPatterns.some(pattern => pattern.test(url));
};

const fetchVideoData = async () => {
  // Clear previous data
  videoData.value = null;
  errorMessage.value = "";
  
  // Validate input
  if (!videoUrl.value.trim()) {
    errorMessage.value = "Please enter a TikTok URL";
    return;
  }
  
  if (!validateTikTokUrl(videoUrl.value)) {
    errorMessage.value = "Please enter a valid TikTok video URL";
    return;
  }

  loading.value = true;

  try {
    // Use the same API as the working page for MP3 extraction
    const response = await fetch("https://dl.tikvid.xyz/api/tiktok", {
      method: "POST",
      headers: { 
        "Content-Type": "application/json",
        "Accept": "application/json"
      },
      body: JSON.stringify({ link: videoUrl.value.trim() }),
    });

    const data = await response.json();
    
    console.log("API Response:", data);

    if (response.ok) {
      // Check if mp3_url exists in the response
      if (data.mp3_url) {
        videoData.value = {
          caption: data.caption || "",
          image: data.image || "",
          mp3_url: data.mp3_url,
          title: data.title || "TikTok Video",
          video_url: data.video_url || ""
        };
      } else if (data.value && data.value.mp3_url) {
        // Alternative structure if API returns { value: { ... } }
        videoData.value = {
          caption: data.value.caption || "",
          image: data.value.image || "",
          mp3_url: data.value.mp3_url,
          title: data.value.title || "TikTok Video",
          video_url: data.value.video_url || ""
        };
      } else {
        errorMessage.value = "Failed to retrieve audio data. The link might be invalid or the video is not accessible.";
      }
    } else {
      errorMessage.value = data.message || "Failed to retrieve video data. Please check the link.";
    }
  } catch (err) {
    console.error("Fetch error:", err);
    errorMessage.value = "Error fetching video data. Please check your connection and try again.";
  } finally {
    loading.value = false;
  }
};

const downloadSound = () => {
  if (!videoData.value || !videoData.value.mp3_url) {
    errorMessage.value = "No audio available for download";
    return;
  }
  
  isDownloading.value = true;
  
  try {
    // Using the same method as the working example
    const url = videoData.value.mp3_url;
    const uniqueId = Math.random().toString(36).substring(2, 8).toUpperCase();
    const filename = `tiksave.one_${uniqueId}_audio_${Date.now()}.mp3`;
    
    console.log("Downloading from URL:", url);
    
    // Create anchor element and trigger download
    const link = document.createElement('a');
    link.href = url;
    link.download = filename;
    link.target = '_blank'; // Open in new tab if direct download doesn't work
    
    // Append to body, click, and remove
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    
  } catch (err) {
    console.error("Download error:", err);
    errorMessage.value = "Failed to download audio. Please try again.";
    
    // Fallback: Open the URL in a new tab
    setTimeout(() => {
      if (videoData.value && videoData.value.mp3_url) {
        window.open(videoData.value.mp3_url, '_blank');
      }
    }, 500);
  } finally {
    isDownloading.value = false;
  }
};

const toggleAnswer = (index) => {
  faqs.value[index].open = !faqs.value[index].open;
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
  transition: background-color 0.3s ease;
}

.btn-pink:hover:not(:disabled) {
  background-color: #ff6a2a;
}

.btn-pink:disabled {
  background-color: #ff9966;
  opacity: 0.7;
}

.input-group .form-control {
  border-radius: 0.25rem 0 0 0.25rem;
  border: 1px solid #444;
}

.input-group .form-control:focus {
  box-shadow: 0 0 0 0.2rem rgba(255, 74, 1, 0.25);
  border-color: #ff4a01;
}

.card {
  color: #f1f1f1;
  background-color: #2a2a2a;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
  border: 1px solid #444;
}

.spinner-border.text-pink {
  color: #ff4a01;
  width: 3rem;
  height: 3rem;
}

.alert {
  max-width: 500px;
  margin: 0 auto;
}

.btn-outline-secondary {
  border-color: #666;
  color: #ddd;
}

.btn-outline-secondary:hover {
  background-color: #444;
  border-color: #888;
  color: #fff;
}

.content-section {
  background-color: #333;
  color: #fff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.25);
  max-width: 700px;
}

.content-section h2, 
.content-section h3 {
  color: #ff4a01;
}

.faq-section {
  width: 100%;
}

.faq-item {
  margin-bottom: 1rem;
}

.faq-question {
  font-size: 1.1rem;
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

/* Responsive adjustments */
@media (max-width: 768px) {
  .display-3 {
    font-size: 2.5rem;
  }
  
  .card {
    margin: 0 15px;
    max-width: 100%;
  }
  
  .content-section {
    padding: 20px;
    margin: 0 15px;
  }
}
</style>