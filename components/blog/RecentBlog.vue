<template>
    <div class="recent-blog">
      <h2 class="text-center mb-4">Recent Blog Posts</h2>
      <ul>
        <li v-for="post in posts" :key="post._path" class="mb-3">
          <NuxtLink :to="post._path" class="text-decoration-none text-pink">
            {{ post.title }}
          </NuxtLink>
          <p class="text-muted">{{ post.description }}</p>
        </li>
      </ul>
    </div>
  </template>
  
  <script setup>
  const { data: posts } = await useAsyncData('recent-posts', () => {
    return queryContent('/')
      .sort({ date: -1 })
      .limit(5)
      .find()
  });
  </script>
  
  <style scoped>
  .recent-blog {
    margin-bottom: 2rem;
  }
  
  .text-pink {
    color: #ff4a01;
  }
  
  .text-muted {
    color: #6c757d;
  }
  </style>