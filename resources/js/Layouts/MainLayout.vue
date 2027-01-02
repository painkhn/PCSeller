<script setup lang="ts">
import Header from '@/Components/Main/Header/Index.vue'
</script>

<template>
    <Header />

    <main class="py-4">
        <slot />
    </main>
</template>