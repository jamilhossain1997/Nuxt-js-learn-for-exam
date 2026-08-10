<script setup lang="ts">
import Footer from '~/components/Footer.vue';
import Header from '~/components/header.vue';

</script>

<template>
    <Header />

   <slot />
    <Footer />
</template>