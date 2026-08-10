<script setup>
  const { data:user } = useFetch('https://api.github.com/users/octocat');
</script>

<template>
  <div>
    <h1>Github User: {{ user?.login }}</h1>
    <p>Name: {{ user?.name }}</p>
    <p>Location: {{ user?.location }}</p>
    <p>Public Repos: {{ user?.public_repos }}</p>
  </div>
</template>