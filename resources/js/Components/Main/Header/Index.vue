<script setup lang="ts">
import Logo from '@/Components/Main/Logo/Index.vue'
import Navigation from './Navigation.vue';
import RightNavigation from './RightNavigation.vue';
</script>

<template>
    <header class="w-full bg-gray-100 border-b border-gray-300 transition-all hover:py-2">
        <div class="w-2/3 h-auto mx-auto py-4 grid grid-cols-3 items-center">
            <Logo />
            <Navigation />
            <RightNavigation />
        </div>
    </header>
</template>