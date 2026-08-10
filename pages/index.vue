
<script setup>
  useHead({
    title: 'Home Page',
    scripts: [
      { src: 'https://example.com/script.js', async: true }
    ],
    meta: [
      { name: 'description', content: 'This is the home page of my Nuxt app.' }
    ]
  });

  const { data: userDetails } = await useFetch('/api/userdetails');

</script>
<template>
  <div>
    <h1>Home Pages</h1>
    {{ userDetails?.name }} - {{ userDetails?.email }}
    <NuxtLink to="/about">About</NuxtLink>
  </div>
</template>