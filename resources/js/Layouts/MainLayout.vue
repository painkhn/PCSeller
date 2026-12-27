<script setup lang="ts">
import Header from '@/Components/Main/Header/Index.vue'
</script>

<template>
    <Header />

    <main class="w-2/3 mx-auto py-4">
        <slot />
    </main>
</template>