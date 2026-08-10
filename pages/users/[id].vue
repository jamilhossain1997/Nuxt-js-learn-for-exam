
<script setup>
   const route = useRoute();
</script>
<template>
  <div>
    <h1>User ID: {{ route.params.id }}</h1>

    <p>{{ route.query.search }}</p>
  </div>
</template>