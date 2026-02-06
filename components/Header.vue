<template>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow">
      <div class="container">
        <NuxtLink class="navbar-brand d-flex align-items-center text-white" to="/">
          <svg
            width="30"
            height="30"
            viewBox="0 0 50 56"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
            class="me-2"
          >
            <path
              d="M23.2732 0.2528C20.8078 1.18964 2.12023 12.2346 1.08477 13.3686C0 14.552 0 14.7493 0 27.7665C0 39.6496 0.0986153 41.1289 0.83823 42.0164C2.12023 43.5449 23.2239 55.4774 24.6538 55.5267C25.9358 55.576 46.1027 44.3832 48.2229 42.4602C49.3077 41.474 49.3077 41.3261 49.3077 27.8158C49.3077 14.3055 49.3077 14.1576 48.2229 13.1714C46.6451 11.7415 27.1192 0.450027 25.64 0.104874C24.9497 -0.0923538 23.9142 0.00625992 23.2732 0.2528Z"
              fill="#ffffff"
            />
          </svg>
          <span class="ms-2 fw-bold">Tiksave</span>
        </NuxtLink>
  
        <button
          class="navbar-toggler"
          type="button"
          @click="toggleNavbar"
          aria-expanded="false"
          aria-label="Toggle navigation"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
  
        <div class="collapse navbar-collapse" :class="{ show: navbarOpen }" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="/" @click="closeNavbar">Home</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="#/about" @click="closeNavbar">About</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="#/contact" @click="closeNavbar">Contact</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="/blog" @click="closeNavbar">Blog</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="/download-tiktok-slides" @click="closeNavbar">TikTok Slides Downloader</NuxtLink>
            </li>
            <li class="nav-item">
              <NuxtLink class="nav-link text-white" to="/download-tiktok-sound" @click="closeNavbar">TikTok Sounds Downloader</NuxtLink>
            </li>
          </ul>
        </div>
  
      </div>
      <div v-if="navbarOpen" class="nav-overlay" @click="closeNavbar"></div>
    </nav>
  </template>
  
  <script setup>
  import { ref } from 'vue';
  
  const navbarOpen = ref(false);
  
  const toggleNavbar = () => {
    navbarOpen.value = !navbarOpen.value;
  };
  
  const closeNavbar = () => {
    navbarOpen.value = false;
  };
  </script>
  
  <style scoped>
  .navbar {
    background-color: #1e1e1e;
  }
  
  .navbar-toggler-icon {
    background-image: url("data:image/svg+xml;charset=utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 30 30'%3E%3Cpath stroke='rgba(255, 255, 255, 0.9)' stroke-width='2' d='M4 7h22M4 15h22M4 23h22'/%3E%3C/svg%3E");
  }
  
  .navbar-toggler {
    border-color: rgba(255, 255, 255, 0.2);
  }
  
  .navbar-brand span {
    color: #ffffff;
  }
  
  .nav-link {
    font-size: 1rem;
    transition: color 0.3s;
  }
  
  .nav-link:hover {
    color: #ff4a01;
  }
  
  .dropdown-menu {
    border: none;
    border-radius: 8px;
  }
  
  .dropdown-item {
    font-size: 0.9rem;
  }
  
  .dropdown-item:hover {
    background-color: #ff4a01;
    color: #ffffff;
  }
  
  .navbar-toggler {
    width: 50px;
    height: 50px;
    padding: 0;
    border-radius: 50%;
    transition: 0.3s ease-in-out;
    flex-shrink: 0;
  }
  
  .navbar-toggler:focus {
    box-shadow: none;
  }
  
  .nav-overlay {
    position: fixed;
    background: rgba(0, 0, 0, 0.7);
    width: 100vw;
    height: 100vh;
    top: 0;
    left: 0;
    z-index: 2;
    display: none;
    transition: 0.5s ease-in-out;
  }
  
  .nav-overlay.active {
    display: block;
  }
  
  @media screen and (max-width: 991px) {
    .navbar-collapse {
      position: fixed;
      top: 60px;
      left: 0;
      background: rgba(33, 37, 41, 0.8); 
      backdrop-filter: blur(5px);
      width: 100%;
      height: calc(100% - 60px);
      z-index: 9999;
      padding: 25px;
      transform: translateY(-100%);
      visibility: hidden;
      opacity: 0;
      transition: 0.5s ease-in-out;
    }
  
    .navbar-collapse.show {
      transform: translateY(0);
      visibility: visible;
      opacity: 1;
    }
  
    .navbar-toggler {
      z-index: 10;
    }
  }
  </style>
  