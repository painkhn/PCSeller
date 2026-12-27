<script setup lang="ts">
import HeadBlock from '@/Components/Home/HeadBlock.vue';
import WhyBlock from '@/Components/Home/WhyBlock.vue';
import MainLayout from '@/Layouts/MainLayout.vue';
import { Head } from '@inertiajs/vue3';


</script>

<template>
    <Head title="Главная страница" />

    <MainLayout>
        <HeadBlock />
        <WhyBlock />
    </MainLayout>
</template>