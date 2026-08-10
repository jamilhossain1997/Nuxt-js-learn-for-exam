<script setup>
   const {data: users} = await useFetch('https://api.github.com/users');
</script>
<template>
    <h1> Github users</h1>
    <ul>
        <li v-for="user in users" :key="user.id">
            <NuxtLink :to="`/users/${user.id}`">
                {{ user.login }}
            </NuxtLink>
        </li>

        <li v-if="!users || users.length === 0">No users found.</li>
    </ul>
</template>