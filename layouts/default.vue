<template>
    <div>
      <Header />
      <AdComponent backgroundColor="rgb(32 36 40)" />
      <NuxtPage />
      <Footer />
    </div>
  </template>
  
  <script setup>
  import Header from '~/components/Header.vue';
  import Footer from '~/components/Footer.vue';
  import AdComponent from '~~/components/Ads/50x250ads.vue'
  </script>
  