<template>
    <div
      class="ad-container d-flex justify-content-center pt-3"
      :style="{ backgroundColor }"
    >
      <div ref="adContainer"></div>
    </div>
  </template>
  
  <script>
  export default {
    name: 'AdComponent2',
    props: {
      backgroundColor: {
        type: String,
        default: '#000', // Default background color
      },
    },
    mounted() {
      window.atOptions = {
        key: '9918157b7b5e72f023a2c0655997b439',
        format: 'iframe',
        height: 250,
        width: 300,
        params: {},
      };
  
      const script = document.createElement('script');
      script.type = 'text/javascript';
      script.src =
        '//www.highperformanceformat.com/9918157b7b5e72f023a2c0655997b439/invoke.js';
      this.$refs.adContainer.appendChild(script);
    },
  };
  </script>
  
  <style scoped>
  .ad-container {
    background-color: #000;
  }
  </style>
  