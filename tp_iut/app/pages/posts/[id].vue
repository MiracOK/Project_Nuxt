<script setup lang="ts">
const route = useRoute()
// Lorsque vous accédez à /posts/1, route.params.id vaudra 1
console.log(route.params.id)
</script>

<template>
    <div v-if="route.params.id === '1'">
        <h1>C’est l’heure du duel</h1>
        <NuxtLink to="/posts/2">Article 2</NuxtLink>
    </div>
    <div v-if="route.params.id === '2'">
        <h1>En avant Pikachu</h1>
        <NuxtLink to="/posts/1">Article 1</NuxtLink>
    </div>
</template>