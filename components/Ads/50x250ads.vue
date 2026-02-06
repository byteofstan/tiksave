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
  name: 'AdComponent',
  props: {
    backgroundColor: {
      type: String,
      default: '#000', // Default background color
    },
  },
  mounted() {
    window.atOptions = {
      key: 'fb467fc07fb91a4bb9eeec63ac9a5308',
      format: 'iframe',
      height: 50,
      width: 320,
      params: {},
    };

    const script = document.createElement('script');
    script.type = 'text/javascript';
    script.src =
      '//www.highperformanceformat.com/fb467fc07fb91a4bb9eeec63ac9a5308/invoke.js';
    this.$refs.adContainer.appendChild(script);
  },
};
</script>

<style scoped>
.ad-container {
  background-color: #000;
}
</style>
