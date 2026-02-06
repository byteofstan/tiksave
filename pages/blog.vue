<template>
  <div class="d-flex flex-column min-vh-100 bg-dark text-white">
    <div class="container d-flex flex-column align-items-center justify-content-center flex-grow py-5">
      <h1 class="text-center display-3 fw-bold mb-4">
        TikTok Downloader Blog
      </h1>
      <p class="text-center">
        Explore our collection of articles to learn how to download TikTok videos, photos, and MP3s.
      </p>

      <section class="content-section mt-5" style="text-align:left; width: 100%; max-width: 1200px;">
        <div class="row">
          <div v-for="article in articles" :key="article.slug" class="col-md-4 mb-4">
            <div class="card bg-secondary text-white h-100">
              <img :src="article.image" class="card-img-top" alt="{{ article.title }}" style="height: 200px; object-fit: cover;">
              <div class="card-body">
                <h5 class="card-title">{{ article.title }}</h5>
                <p class="card-text text-muted">{{ article.description }}</p>
                <a :href="`/${article.slug}`" class="btn btn-pink text-white" style="background-color:#444 !important">Read More</a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
const articles = [
  {
    slug: "how-to-download-tiktok-videos-without-watermark",
    title: "How to Download TikTok Videos Without Watermark",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Learn how to download TikTok videos without watermarks for free. Works on all devices!",
  },
  {
    slug: "best-tiktok-video-downloader-2023",
    title: "Best TikTok Video Downloader 2023",
    image: "/content/tiktok-video-downloader-free.jpeg",
    description: "Discover the best TikTok video downloader in 2023. Fast, free, and works on all devices!",
  },
  {
    slug: "tiktok-video-downloader-free",
    title: "TikTok Video Downloader Free",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok videos for free with our easy-to-use downloader. No fees, no watermarks!",
  },
  {
    slug: "download-tiktok-videos-to-phone",
    title: "Download TikTok Videos to Phone",
    image: "/content/tiktok-videos.jpeg",
    description: "Easily save TikTok videos directly to your phone. Fast, free, and works on all devices!",
  },
  {
    slug: "tiktok-video-downloader-for-pc",
    title: "TikTok Video Downloader for PC",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok videos directly to your PC. Fast, free, and easy to use!",
  },
  {
    slug: "tiktok-mp3-download-online",
    title: "TikTok MP3 Download Online",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Convert TikTok videos to MP3 and download audio files online. Fast, free, and easy!",
  },
  {
    slug: "how-to-save-tiktok-videos-without-app",
    title: "How to Save TikTok Videos Without App",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Save TikTok videos without installing any app. Fast, free, and works on all devices!",
  },
  {
    slug: "tiktok-video-downloader-with-watermark-remover",
    title: "TikTok Video Downloader with Watermark Remover",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok videos and remove watermarks. Fast, free, and works on all devices!",
  },
  {
    slug: "download-tiktok-videos-in-hd-quality",
    title: "Download TikTok Videos in HD Quality",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Save TikTok videos in HD quality. Fast, free, and works on all devices!",
  },
  {
    slug: "tiktok-photo-download-without-watermark",
    title: "TikTok Photo Download Without Watermark",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok photos without watermarks. Fast, free, and works on all devices!",
  },
  {
    slug: "tiktok-video-downloader-for-instagram",
    title: "TikTok Video Downloader for Instagram",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok videos for Instagram. Fast, free, and works on all devices!",
  },
  {
    slug: "how-to-extract-audio-from-tiktok-videos",
    title: "How to Extract Audio from TikTok Videos",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Extract audio from TikTok videos and download as MP3. Fast, free, and easy!",
  },
  {
    slug: "tiktok-video-downloader-for-android",
    title: "TikTok Video Downloader for Android",
    image: "/content/tiktok-video-downloader-for-android.jpeg",
    description: "Download TikTok videos on your Android device. Fast, free, and easy to use!",
  },
  {
    slug: "tiktok-video-downloader-for-iphone",
    title: "TikTok Video Downloader for iPhone",
    image: "/content/tiktok-video-downloader-for-android.jpeg",
    description: "Download TikTok videos on your iPhone. Fast, free, and easy to use!",
  },
  {
    slug: "tiktok-video-downloader-fast",
    title: "TikTok Video Downloader Fast",
    image: "/content/how-to-download-tiktok-videos-without-watermark.jpeg",
    description: "Download TikTok videos quickly and easily. Fast, free, and works on all devices!",
  },
];
</script>

<style scoped>
.bg-dark {
  background-color: #1e1e1e;
}

.text-pink {
  color: #ff4a01;
}

.text-pink:hover {
  color: #ff6b35;
}

.content-section {
  background-color: #2a2a2a;
  padding: 20px;
  border-radius: 12px;
}

.card {
  border: none;
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-5px);
}

.btn-pink {
  background-color: #ff4a01;
  border: none;
}

.btn-pink:hover {
  background-color: #ff6b35;
}

.text-muted {
  color: #a0a0a0;
}
</style>